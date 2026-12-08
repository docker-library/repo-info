## `docker:29-dind`

```console
$ docker pull docker@sha256:637dfe00c0d4978768f4037864ecf8cb35f7a7ca6125f588fda21846f324141f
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
$ docker pull docker@sha256:7cf9bd36769c77fbcdad6eb3d272dff7036ce951202b264ff24918e361d68671
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.4 MB (115398224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ce72e97a9231f950a07a585c867d3165e59c1283509b7b2e6648a82682460f54`
-	Entrypoint: `["dockerd-entrypoint.sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:18:36 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Tue, 08 Dec 2026 01:18:36 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Tue, 08 Dec 2026 01:18:36 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Tue, 08 Dec 2026 01:18:39 GMT
ENV DOCKER_VERSION=29.10.1
# Tue, 08 Dec 2026 01:18:39 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.1.tgz'; 			sha256='061642059fa7f2ed9b2f04a327a951cff4249585cf04b2661c2a6539197c9962'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.1.tgz'; 			sha256='0a5d05059d3d82099a35ec7326120f4789f43b1b238ecc318242b178b986f09c'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.1.tgz'; 			sha256='64e904668b30def335d933d5318b6310927a90a68570073d81741af78e71b1fd'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.1.tgz'; 			sha256='a38c8a9ef6d17bce07499bfd3a3688542274769dc3b4f75c06ea2705fe65053e'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.1.tgz'; 			sha256='431f36bea426544239e95019e85a1d491b1b4817fd393fc5258fb2f000577791'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.1.tgz'; 			sha256='f30e9d9f642feaf4bc175d8c114f4b0bd4fa0032f2352ffbc1d3269592b9c6bf'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.1.tgz'; 			sha256='c161754580a9e74a8af85a78b9ee7c79a5971676c28113b88f117cafd8036728'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Tue, 08 Dec 2026 01:18:39 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Tue, 08 Dec 2026 01:18:40 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Tue, 08 Dec 2026 01:18:40 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Tue, 08 Dec 2026 01:18:40 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64'; 			sha256='cf2713394ca63900da5d00e0be12045634cea93a504e1ab2f2ae24eed7f2d359'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv6'; 			sha256='bcd23bb30aa1743fd88600b9536dd042395ec148aa19abb6752f91e93894a4a0'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv7'; 			sha256='33e4ffe998e3aee4bedeac7d1a4546c8937ecf9d87aa377860efd1591c19245f'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-aarch64'; 			sha256='e169103deb35aa6633a78eca0a2a0658275d573dd689a33c839c71badfa00cce'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-ppc64le'; 			sha256='fc16a478948229883ef48c46347dd34ccf5d27475744c42d39f3e08182dece8c'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-riscv64'; 			sha256='6b1021a5d4676ec4bc039926c1bfb4489fa986b74f385cf7d0baf76f71b5d2e2'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-s390x'; 			sha256='79ae688c1275925fa8931a58912b7bd7c25953c0b7d0b2382b219f8e40d7b62e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Tue, 08 Dec 2026 01:18:40 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Tue, 08 Dec 2026 01:18:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:18:40 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Tue, 08 Dec 2026 01:18:41 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Tue, 08 Dec 2026 01:18:41 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:18:41 GMT
CMD ["sh"]
# Tue, 08 Dec 2026 02:11:17 GMT
RUN set -eux; 	apk add --no-cache 		ip6tables 		iptables 		openssl 		pigz 		shadow-uidmap 		xz 	; # buildkit
# Tue, 08 Dec 2026 02:11:18 GMT
RUN set -eux; 	apk add --no-cache iptables-legacy; 	mkdir -p /usr/local/sbin/.iptables-legacy; 	for f in 		iptables 		iptables-save 		iptables-restore 		ip6tables 		ip6tables-save 		ip6tables-restore 	; do 		b="$(command -v "${f/tables/tables-legacy}")"; 		"$b" --version; 		ln -svT "$b" "/usr/local/sbin/.iptables-legacy/$f"; 	done; 	export PATH="/usr/local/sbin/.iptables-legacy:$PATH"; 	iptables --version | grep legacy # buildkit
# Tue, 08 Dec 2026 02:11:18 GMT
RUN set -eux; 	addgroup -S dockremap; 	adduser -S -G dockremap dockremap; 	echo 'dockremap:165536:65536' >> /etc/subuid; 	echo 'dockremap:165536:65536' >> /etc/subgid # buildkit
# Tue, 08 Dec 2026 02:11:21 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.1.tgz'; 			sha256='061642059fa7f2ed9b2f04a327a951cff4249585cf04b2661c2a6539197c9962'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.1.tgz'; 			sha256='0a5d05059d3d82099a35ec7326120f4789f43b1b238ecc318242b178b986f09c'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.1.tgz'; 			sha256='64e904668b30def335d933d5318b6310927a90a68570073d81741af78e71b1fd'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.1.tgz'; 			sha256='a38c8a9ef6d17bce07499bfd3a3688542274769dc3b4f75c06ea2705fe65053e'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.1.tgz'; 			sha256='431f36bea426544239e95019e85a1d491b1b4817fd393fc5258fb2f000577791'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.1.tgz'; 			sha256='f30e9d9f642feaf4bc175d8c114f4b0bd4fa0032f2352ffbc1d3269592b9c6bf'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.1.tgz'; 			sha256='c161754580a9e74a8af85a78b9ee7c79a5971676c28113b88f117cafd8036728'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		--exclude 'docker/docker' 		--exclude 'docker/containerd' 	; 	rm docker.tgz; 		dockerd --version; 	ctr --version; 	runc --version # buildkit
# Tue, 08 Dec 2026 02:11:21 GMT
ENV DIND_COMMIT=8d9e3502aba39127e4d12196dae16d306f76993d
# Tue, 08 Dec 2026 02:11:21 GMT
RUN set -eux; 	wget -O /usr/local/bin/dind "https://raw.githubusercontent.com/moby/moby/${DIND_COMMIT}/hack/dind"; 	chmod +x /usr/local/bin/dind # buildkit
# Tue, 08 Dec 2026 02:11:21 GMT
COPY dockerd-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 02:11:21 GMT
VOLUME [/var/lib/docker]
# Tue, 08 Dec 2026 02:11:21 GMT
EXPOSE map[2375/tcp:{} 2376/tcp:{}]
# Tue, 08 Dec 2026 02:11:21 GMT
ENTRYPOINT ["dockerd-entrypoint.sh"]
# Tue, 08 Dec 2026 02:11:21 GMT
CMD []
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6362254fe883cba12f99290e8dc4882d7d2e22af783258d52b20b6d91933745d`  
		Last Modified: Tue, 08 Dec 2026 01:18:47 GMT  
		Size: 8.6 MB (8559053 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a801c964d455b3860d926966dc9b1d220de782aca6a8afdad5fcc74f75fa1b0`  
		Last Modified: Tue, 08 Dec 2026 01:18:46 GMT  
		Size: 463.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04820dc33860da71fa5b2a631e10eb130a2808a61806edb8387f9b76283177ca`  
		Last Modified: Tue, 08 Dec 2026 01:18:47 GMT  
		Size: 11.3 MB (11260750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5724428808329e88587024f26f1d8580965a946bd3f7cb979d908220e5e23225`  
		Last Modified: Tue, 08 Dec 2026 01:18:48 GMT  
		Size: 24.1 MB (24051286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a8db2ae23700323da255ebfb104ff6fce2167656226e2f4a6797615ee0ea4c9`  
		Last Modified: Tue, 08 Dec 2026 01:18:48 GMT  
		Size: 11.8 MB (11849681 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6754eb65f93f74daf71dcf7d8ca6aa8706a34892e9d14344345399149115a7e`  
		Last Modified: Tue, 08 Dec 2026 01:18:48 GMT  
		Size: 539.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a3120ed173d2050a5c1492ae9d8054f935015da8020c7e66ea78ed56ac355ec`  
		Last Modified: Tue, 08 Dec 2026 01:18:49 GMT  
		Size: 1.0 KB (1012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e26ec9aece6a71487dd9b64e4fa44ab88098e55541ea121d45b975747c84b8c`  
		Last Modified: Tue, 08 Dec 2026 01:18:49 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c645d6e698ceed848f0d13b6c5bae65f05e282f81beff0b10bda0f7e472ad58a`  
		Last Modified: Tue, 08 Dec 2026 02:11:30 GMT  
		Size: 1.5 MB (1504861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e125bf7b519e87b1fec69720feb05038fec9154fc80b66899e67891b9ece813b`  
		Last Modified: Tue, 08 Dec 2026 02:11:30 GMT  
		Size: 81.1 KB (81078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7234ec250d57a68d078ad649fe3d1a33861665f0ea9a1ee14a1897553572529e`  
		Last Modified: Tue, 08 Dec 2026 02:11:30 GMT  
		Size: 1.0 KB (1015 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25aff1f421612edd4f3c2709d42b509309d6fa0252c44647501184beb5eab747`  
		Last Modified: Tue, 08 Dec 2026 02:11:32 GMT  
		Size: 54.2 MB (54213194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cf65128c487ff51bf7b9af52187bd6734f9e283e7aceda1304018c379fc008a`  
		Last Modified: Tue, 08 Dec 2026 02:11:31 GMT  
		Size: 1.7 KB (1689 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5dd8d56a4e7a82dfb40c3e472eeeff8c466e8232913ab8ba33726d2e1892c7a`  
		Last Modified: Tue, 08 Dec 2026 02:11:32 GMT  
		Size: 3.4 KB (3371 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind` - unknown; unknown

```console
$ docker pull docker@sha256:d6bc7e9ded4b2dc8bbd83bdfad9ceb990fee7fc2b482273c001ac66fd6c34436
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.3 KB (37334 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6813929b76d12d6a8c00dd28685e1dbd81bfe355013362b274470385b23a212`

```dockerfile
```

-	Layers:
	-	`sha256:785203a9bbfd9505505efe184e495c63d2fcc11e799f0d1f4b0172019ffee2fa`  
		Last Modified: Tue, 08 Dec 2026 02:11:30 GMT  
		Size: 37.3 KB (37334 bytes)  
		MIME: application/vnd.in-toto+json

### `docker:29-dind` - linux; arm variant v6

```console
$ docker pull docker@sha256:872ea7bb4f52ba2bd0aa144a66fed4651781fc66040d4199926f493ae640f213
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.1 MB (109136542 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c57d099f9d9ab5a3744cc65df6a24d008a1337840437cda9372c7dbc7e97922a`
-	Entrypoint: `["dockerd-entrypoint.sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:32:17 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Tue, 08 Dec 2026 01:32:18 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Tue, 08 Dec 2026 01:32:18 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Tue, 08 Dec 2026 01:32:22 GMT
ENV DOCKER_VERSION=29.10.1
# Tue, 08 Dec 2026 01:32:22 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.1.tgz'; 			sha256='061642059fa7f2ed9b2f04a327a951cff4249585cf04b2661c2a6539197c9962'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.1.tgz'; 			sha256='0a5d05059d3d82099a35ec7326120f4789f43b1b238ecc318242b178b986f09c'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.1.tgz'; 			sha256='64e904668b30def335d933d5318b6310927a90a68570073d81741af78e71b1fd'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.1.tgz'; 			sha256='a38c8a9ef6d17bce07499bfd3a3688542274769dc3b4f75c06ea2705fe65053e'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.1.tgz'; 			sha256='431f36bea426544239e95019e85a1d491b1b4817fd393fc5258fb2f000577791'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.1.tgz'; 			sha256='f30e9d9f642feaf4bc175d8c114f4b0bd4fa0032f2352ffbc1d3269592b9c6bf'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.1.tgz'; 			sha256='c161754580a9e74a8af85a78b9ee7c79a5971676c28113b88f117cafd8036728'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Tue, 08 Dec 2026 01:32:22 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Tue, 08 Dec 2026 01:32:25 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Tue, 08 Dec 2026 01:32:25 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Tue, 08 Dec 2026 01:32:27 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64'; 			sha256='cf2713394ca63900da5d00e0be12045634cea93a504e1ab2f2ae24eed7f2d359'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv6'; 			sha256='bcd23bb30aa1743fd88600b9536dd042395ec148aa19abb6752f91e93894a4a0'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv7'; 			sha256='33e4ffe998e3aee4bedeac7d1a4546c8937ecf9d87aa377860efd1591c19245f'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-aarch64'; 			sha256='e169103deb35aa6633a78eca0a2a0658275d573dd689a33c839c71badfa00cce'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-ppc64le'; 			sha256='fc16a478948229883ef48c46347dd34ccf5d27475744c42d39f3e08182dece8c'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-riscv64'; 			sha256='6b1021a5d4676ec4bc039926c1bfb4489fa986b74f385cf7d0baf76f71b5d2e2'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-s390x'; 			sha256='79ae688c1275925fa8931a58912b7bd7c25953c0b7d0b2382b219f8e40d7b62e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Tue, 08 Dec 2026 01:32:27 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Tue, 08 Dec 2026 01:32:27 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:32:27 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Tue, 08 Dec 2026 01:32:27 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Tue, 08 Dec 2026 01:32:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:32:27 GMT
CMD ["sh"]
# Tue, 08 Dec 2026 02:10:12 GMT
RUN set -eux; 	apk add --no-cache 		ip6tables 		iptables 		openssl 		pigz 		shadow-uidmap 		xz 	; # buildkit
# Tue, 08 Dec 2026 02:10:13 GMT
RUN set -eux; 	apk add --no-cache iptables-legacy; 	mkdir -p /usr/local/sbin/.iptables-legacy; 	for f in 		iptables 		iptables-save 		iptables-restore 		ip6tables 		ip6tables-save 		ip6tables-restore 	; do 		b="$(command -v "${f/tables/tables-legacy}")"; 		"$b" --version; 		ln -svT "$b" "/usr/local/sbin/.iptables-legacy/$f"; 	done; 	export PATH="/usr/local/sbin/.iptables-legacy:$PATH"; 	iptables --version | grep legacy # buildkit
# Tue, 08 Dec 2026 02:10:13 GMT
RUN set -eux; 	addgroup -S dockremap; 	adduser -S -G dockremap dockremap; 	echo 'dockremap:165536:65536' >> /etc/subuid; 	echo 'dockremap:165536:65536' >> /etc/subgid # buildkit
# Tue, 08 Dec 2026 02:10:17 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.1.tgz'; 			sha256='061642059fa7f2ed9b2f04a327a951cff4249585cf04b2661c2a6539197c9962'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.1.tgz'; 			sha256='0a5d05059d3d82099a35ec7326120f4789f43b1b238ecc318242b178b986f09c'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.1.tgz'; 			sha256='64e904668b30def335d933d5318b6310927a90a68570073d81741af78e71b1fd'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.1.tgz'; 			sha256='a38c8a9ef6d17bce07499bfd3a3688542274769dc3b4f75c06ea2705fe65053e'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.1.tgz'; 			sha256='431f36bea426544239e95019e85a1d491b1b4817fd393fc5258fb2f000577791'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.1.tgz'; 			sha256='f30e9d9f642feaf4bc175d8c114f4b0bd4fa0032f2352ffbc1d3269592b9c6bf'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.1.tgz'; 			sha256='c161754580a9e74a8af85a78b9ee7c79a5971676c28113b88f117cafd8036728'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		--exclude 'docker/docker' 		--exclude 'docker/containerd' 	; 	rm docker.tgz; 		dockerd --version; 	ctr --version; 	runc --version # buildkit
# Tue, 08 Dec 2026 02:10:17 GMT
ENV DIND_COMMIT=8d9e3502aba39127e4d12196dae16d306f76993d
# Tue, 08 Dec 2026 02:10:17 GMT
RUN set -eux; 	wget -O /usr/local/bin/dind "https://raw.githubusercontent.com/moby/moby/${DIND_COMMIT}/hack/dind"; 	chmod +x /usr/local/bin/dind # buildkit
# Tue, 08 Dec 2026 02:10:17 GMT
COPY dockerd-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 02:10:17 GMT
VOLUME [/var/lib/docker]
# Tue, 08 Dec 2026 02:10:17 GMT
EXPOSE map[2375/tcp:{} 2376/tcp:{}]
# Tue, 08 Dec 2026 02:10:17 GMT
ENTRYPOINT ["dockerd-entrypoint.sh"]
# Tue, 08 Dec 2026 02:10:17 GMT
CMD []
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ecc2d62ba18ed539fe7a187788a238407b29fec403b109bf7bcd7f77daf86e8`  
		Last Modified: Tue, 08 Dec 2026 01:32:34 GMT  
		Size: 8.5 MB (8483832 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a35448dcb5b453c8099d51b22f17145d659ee2f976e37d1996863a82230504e`  
		Last Modified: Tue, 08 Dec 2026 01:32:33 GMT  
		Size: 463.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e562841222eed1810c4598a97e38adb5a629758d2f0fb4c87cb9f86208359d1`  
		Last Modified: Tue, 08 Dec 2026 01:32:34 GMT  
		Size: 10.7 MB (10685013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad1bbd679a77aa1a530acb0718127b301685286951e91a0ad57c950f0ac67521`  
		Last Modified: Tue, 08 Dec 2026 01:32:34 GMT  
		Size: 22.7 MB (22652642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d79ec501893b60cca46a5945ba59721fba1363790fe7d6bf1b67494fd0ceeb4d`  
		Last Modified: Tue, 08 Dec 2026 01:32:35 GMT  
		Size: 11.2 MB (11247205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d79a38b122534bc1ee19caf38ec1724391e809dd85a70dd58e11d824468de3e0`  
		Last Modified: Tue, 08 Dec 2026 01:32:35 GMT  
		Size: 537.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f36ffbe1fed822c43b1c8bb4a2814dc39a167fc6beb069cdd98744f9b1effbda`  
		Last Modified: Tue, 08 Dec 2026 01:32:35 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38b593dd0e5827e076733ec7546dfabec2e308e9dfff242a02a2f14acbbaed4d`  
		Last Modified: Tue, 08 Dec 2026 01:32:36 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17178f371fdcc194d24dfcab0d187767e2b2f5a172a232c874c31af2f63c1de2`  
		Last Modified: Tue, 08 Dec 2026 02:10:26 GMT  
		Size: 1.5 MB (1503244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e8c2ac812be25daeed860642f856642f7ec279d1164711c78eae8d0242f052b`  
		Last Modified: Tue, 08 Dec 2026 02:10:26 GMT  
		Size: 79.8 KB (79781 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abfd82d4337d6e795e542cf452cf8ab70ce44a3af4cd4eff94dae7f58298e427`  
		Last Modified: Tue, 08 Dec 2026 02:10:26 GMT  
		Size: 1.0 KB (1017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a84329284f041e42886de8e8870abfbc86fec3ea9344d964d3279929b01713`  
		Last Modified: Tue, 08 Dec 2026 02:10:27 GMT  
		Size: 50.9 MB (50898385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e37a3038d12fdc6b098811c80971bcf6a6d0a84e8e32b21cf56defcb15da2b66`  
		Last Modified: Tue, 08 Dec 2026 02:10:27 GMT  
		Size: 1.7 KB (1690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38a968757a8b9ce148fe012c6f9f8ae263dbd3310a776bcc4fdc1f9dfbad77db`  
		Last Modified: Tue, 08 Dec 2026 02:10:27 GMT  
		Size: 3.4 KB (3370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind` - unknown; unknown

```console
$ docker pull docker@sha256:1a6feba35cf1e4ac29df582af1d3a33fb239d069061ba1f44bf064a7521981ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.5 KB (37514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2fbe68b732eed0c52b855a8a8330a25279dc78ad04e1d459f39ebec835024d2`

```dockerfile
```

-	Layers:
	-	`sha256:967cc53bd63dbf371ecbd6cdde7519d9c4cc38a27561b64dba8bfd60287ef047`  
		Last Modified: Tue, 08 Dec 2026 02:10:26 GMT  
		Size: 37.5 KB (37514 bytes)  
		MIME: application/vnd.in-toto+json

### `docker:29-dind` - linux; arm variant v7

```console
$ docker pull docker@sha256:25fe2b1d83f5c1e23597af87a9260b0a74c6a157adb3b7d2d0665c00377a2033
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **107.8 MB (107777581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08b63ddf68545a9a4992af8fe047c958f8a2f6f8de4f7988aeee0a42e59bc33c`
-	Entrypoint: `["dockerd-entrypoint.sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:44:33 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Tue, 08 Dec 2026 01:44:33 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Tue, 08 Dec 2026 01:44:34 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Tue, 08 Dec 2026 01:44:38 GMT
ENV DOCKER_VERSION=29.10.1
# Tue, 08 Dec 2026 01:44:38 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.1.tgz'; 			sha256='061642059fa7f2ed9b2f04a327a951cff4249585cf04b2661c2a6539197c9962'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.1.tgz'; 			sha256='0a5d05059d3d82099a35ec7326120f4789f43b1b238ecc318242b178b986f09c'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.1.tgz'; 			sha256='64e904668b30def335d933d5318b6310927a90a68570073d81741af78e71b1fd'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.1.tgz'; 			sha256='a38c8a9ef6d17bce07499bfd3a3688542274769dc3b4f75c06ea2705fe65053e'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.1.tgz'; 			sha256='431f36bea426544239e95019e85a1d491b1b4817fd393fc5258fb2f000577791'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.1.tgz'; 			sha256='f30e9d9f642feaf4bc175d8c114f4b0bd4fa0032f2352ffbc1d3269592b9c6bf'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.1.tgz'; 			sha256='c161754580a9e74a8af85a78b9ee7c79a5971676c28113b88f117cafd8036728'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Tue, 08 Dec 2026 01:44:38 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Tue, 08 Dec 2026 01:44:41 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Tue, 08 Dec 2026 01:44:41 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Tue, 08 Dec 2026 01:44:42 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64'; 			sha256='cf2713394ca63900da5d00e0be12045634cea93a504e1ab2f2ae24eed7f2d359'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv6'; 			sha256='bcd23bb30aa1743fd88600b9536dd042395ec148aa19abb6752f91e93894a4a0'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv7'; 			sha256='33e4ffe998e3aee4bedeac7d1a4546c8937ecf9d87aa377860efd1591c19245f'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-aarch64'; 			sha256='e169103deb35aa6633a78eca0a2a0658275d573dd689a33c839c71badfa00cce'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-ppc64le'; 			sha256='fc16a478948229883ef48c46347dd34ccf5d27475744c42d39f3e08182dece8c'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-riscv64'; 			sha256='6b1021a5d4676ec4bc039926c1bfb4489fa986b74f385cf7d0baf76f71b5d2e2'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-s390x'; 			sha256='79ae688c1275925fa8931a58912b7bd7c25953c0b7d0b2382b219f8e40d7b62e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Tue, 08 Dec 2026 01:44:42 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Tue, 08 Dec 2026 01:44:42 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:44:42 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Tue, 08 Dec 2026 01:44:43 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Tue, 08 Dec 2026 01:44:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:44:43 GMT
CMD ["sh"]
# Tue, 08 Dec 2026 02:10:12 GMT
RUN set -eux; 	apk add --no-cache 		ip6tables 		iptables 		openssl 		pigz 		shadow-uidmap 		xz 	; # buildkit
# Tue, 08 Dec 2026 02:10:12 GMT
RUN set -eux; 	apk add --no-cache iptables-legacy; 	mkdir -p /usr/local/sbin/.iptables-legacy; 	for f in 		iptables 		iptables-save 		iptables-restore 		ip6tables 		ip6tables-save 		ip6tables-restore 	; do 		b="$(command -v "${f/tables/tables-legacy}")"; 		"$b" --version; 		ln -svT "$b" "/usr/local/sbin/.iptables-legacy/$f"; 	done; 	export PATH="/usr/local/sbin/.iptables-legacy:$PATH"; 	iptables --version | grep legacy # buildkit
# Tue, 08 Dec 2026 02:10:13 GMT
RUN set -eux; 	addgroup -S dockremap; 	adduser -S -G dockremap dockremap; 	echo 'dockremap:165536:65536' >> /etc/subuid; 	echo 'dockremap:165536:65536' >> /etc/subgid # buildkit
# Tue, 08 Dec 2026 02:10:16 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.1.tgz'; 			sha256='061642059fa7f2ed9b2f04a327a951cff4249585cf04b2661c2a6539197c9962'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.1.tgz'; 			sha256='0a5d05059d3d82099a35ec7326120f4789f43b1b238ecc318242b178b986f09c'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.1.tgz'; 			sha256='64e904668b30def335d933d5318b6310927a90a68570073d81741af78e71b1fd'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.1.tgz'; 			sha256='a38c8a9ef6d17bce07499bfd3a3688542274769dc3b4f75c06ea2705fe65053e'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.1.tgz'; 			sha256='431f36bea426544239e95019e85a1d491b1b4817fd393fc5258fb2f000577791'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.1.tgz'; 			sha256='f30e9d9f642feaf4bc175d8c114f4b0bd4fa0032f2352ffbc1d3269592b9c6bf'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.1.tgz'; 			sha256='c161754580a9e74a8af85a78b9ee7c79a5971676c28113b88f117cafd8036728'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		--exclude 'docker/docker' 		--exclude 'docker/containerd' 	; 	rm docker.tgz; 		dockerd --version; 	ctr --version; 	runc --version # buildkit
# Tue, 08 Dec 2026 02:10:16 GMT
ENV DIND_COMMIT=8d9e3502aba39127e4d12196dae16d306f76993d
# Tue, 08 Dec 2026 02:10:16 GMT
RUN set -eux; 	wget -O /usr/local/bin/dind "https://raw.githubusercontent.com/moby/moby/${DIND_COMMIT}/hack/dind"; 	chmod +x /usr/local/bin/dind # buildkit
# Tue, 08 Dec 2026 02:10:16 GMT
COPY dockerd-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 02:10:16 GMT
VOLUME [/var/lib/docker]
# Tue, 08 Dec 2026 02:10:16 GMT
EXPOSE map[2375/tcp:{} 2376/tcp:{}]
# Tue, 08 Dec 2026 02:10:16 GMT
ENTRYPOINT ["dockerd-entrypoint.sh"]
# Tue, 08 Dec 2026 02:10:16 GMT
CMD []
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51c407290f9a978377882a8c498588c2932ba709eae57cbc59677db68907b4fa`  
		Last Modified: Tue, 08 Dec 2026 01:44:49 GMT  
		Size: 7.7 MB (7736982 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05299f41ab536e10c89e60d47bbd2d5941b9e41f90aa8d4b86f2bfd7c68e2e71`  
		Last Modified: Tue, 08 Dec 2026 01:44:48 GMT  
		Size: 463.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a99f3f0ac0d2407a09791eb7d4ec682be94bfbe7d0e05eec5da607992fd6964b`  
		Last Modified: Tue, 08 Dec 2026 01:44:49 GMT  
		Size: 10.7 MB (10673831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd55c8ff1a3771ae87726a1258624b9656faa84a8d83a459616261513ae8971a`  
		Last Modified: Tue, 08 Dec 2026 01:44:49 GMT  
		Size: 22.6 MB (22631742 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c71489986cba99b1a33f46440198da528caa9c8544e1bb8e0369219007f45e9`  
		Last Modified: Tue, 08 Dec 2026 01:44:50 GMT  
		Size: 11.2 MB (11236654 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9fbe4fe63cb1ba15c87cb8db1978d709c0d583eac617ec82bae6f68cc919b18`  
		Last Modified: Tue, 08 Dec 2026 01:44:50 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca43a0912a664f40c522ae619fc45c8675ce9442cb4fa5527e494a9a0ac6ce31`  
		Last Modified: Tue, 08 Dec 2026 01:44:50 GMT  
		Size: 1.0 KB (1013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b4ff4cb82b035d87425da2c1cd5da18e664dd97f34b35abea32abeaead448a9`  
		Last Modified: Tue, 08 Dec 2026 01:44:51 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0ede6fa1d404bf248cd50cacf6efd28efb62599690ef64e1d5c3f6e0938dbf6`  
		Last Modified: Tue, 08 Dec 2026 02:10:25 GMT  
		Size: 1.4 MB (1390800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3eec3326042cb4b812d06d4a73a798e2fed9add7c654f6223af60d3abaf2c1d`  
		Last Modified: Tue, 08 Dec 2026 02:10:25 GMT  
		Size: 76.2 KB (76157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b087d20b4921c40ccede30116f1a27fd175d4bc98a13ffe2215185e25dacbbb2`  
		Last Modified: Tue, 08 Dec 2026 02:10:25 GMT  
		Size: 1.0 KB (1018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9776f3d9125469bdae1699b4e087b9d70909c7d24c8fc65289ea674498ddee2`  
		Last Modified: Tue, 08 Dec 2026 02:10:27 GMT  
		Size: 50.7 MB (50737660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3b19c59c61e422416a693b4f3255fc07d2dfce076182579ef1f5986272144d4`  
		Last Modified: Tue, 08 Dec 2026 02:10:27 GMT  
		Size: 1.7 KB (1687 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:593ef3fa915e5d947925757a433de1b97af2e9f56f7eec658f49c093613e3f6a`  
		Last Modified: Tue, 08 Dec 2026 02:10:27 GMT  
		Size: 3.4 KB (3369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind` - unknown; unknown

```console
$ docker pull docker@sha256:0dd01400d5bc1e4ef0fc0fc2b5230399e4cf5e4665d9a1d4b7621d9d9fd8a038
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.5 KB (37513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33cf8a1fb55575c4316a41ea6517c74585f9002f5e8812fbc663a4d82bf7900e`

```dockerfile
```

-	Layers:
	-	`sha256:413a0fda73c0fb99eebd783c917542fc88806f74b0886ac0c721dbe031cc8e09`  
		Last Modified: Tue, 08 Dec 2026 02:10:25 GMT  
		Size: 37.5 KB (37513 bytes)  
		MIME: application/vnd.in-toto+json

### `docker:29-dind` - linux; arm64 variant v8

```console
$ docker pull docker@sha256:5f253cd47bcb974a8ccc61ef2232487589b73434c82519aac0ee20696c981310
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **106.6 MB (106576093 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa8045ee7fd0c349e44deeb9abbace0c730a5c2f8e2ac40affaeed74f95c7ce6`
-	Entrypoint: `["dockerd-entrypoint.sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:21:30 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Tue, 08 Dec 2026 01:21:31 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Tue, 08 Dec 2026 01:21:31 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Tue, 08 Dec 2026 01:21:33 GMT
ENV DOCKER_VERSION=29.10.1
# Tue, 08 Dec 2026 01:21:33 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.1.tgz'; 			sha256='061642059fa7f2ed9b2f04a327a951cff4249585cf04b2661c2a6539197c9962'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.1.tgz'; 			sha256='0a5d05059d3d82099a35ec7326120f4789f43b1b238ecc318242b178b986f09c'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.1.tgz'; 			sha256='64e904668b30def335d933d5318b6310927a90a68570073d81741af78e71b1fd'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.1.tgz'; 			sha256='a38c8a9ef6d17bce07499bfd3a3688542274769dc3b4f75c06ea2705fe65053e'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.1.tgz'; 			sha256='431f36bea426544239e95019e85a1d491b1b4817fd393fc5258fb2f000577791'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.1.tgz'; 			sha256='f30e9d9f642feaf4bc175d8c114f4b0bd4fa0032f2352ffbc1d3269592b9c6bf'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.1.tgz'; 			sha256='c161754580a9e74a8af85a78b9ee7c79a5971676c28113b88f117cafd8036728'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Tue, 08 Dec 2026 01:21:33 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Tue, 08 Dec 2026 01:21:34 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Tue, 08 Dec 2026 01:21:34 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Tue, 08 Dec 2026 01:21:35 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64'; 			sha256='cf2713394ca63900da5d00e0be12045634cea93a504e1ab2f2ae24eed7f2d359'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv6'; 			sha256='bcd23bb30aa1743fd88600b9536dd042395ec148aa19abb6752f91e93894a4a0'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv7'; 			sha256='33e4ffe998e3aee4bedeac7d1a4546c8937ecf9d87aa377860efd1591c19245f'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-aarch64'; 			sha256='e169103deb35aa6633a78eca0a2a0658275d573dd689a33c839c71badfa00cce'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-ppc64le'; 			sha256='fc16a478948229883ef48c46347dd34ccf5d27475744c42d39f3e08182dece8c'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-riscv64'; 			sha256='6b1021a5d4676ec4bc039926c1bfb4489fa986b74f385cf7d0baf76f71b5d2e2'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-s390x'; 			sha256='79ae688c1275925fa8931a58912b7bd7c25953c0b7d0b2382b219f8e40d7b62e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Tue, 08 Dec 2026 01:21:35 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Tue, 08 Dec 2026 01:21:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:21:35 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Tue, 08 Dec 2026 01:21:35 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Tue, 08 Dec 2026 01:21:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:21:35 GMT
CMD ["sh"]
# Tue, 08 Dec 2026 02:11:31 GMT
RUN set -eux; 	apk add --no-cache 		ip6tables 		iptables 		openssl 		pigz 		shadow-uidmap 		xz 	; # buildkit
# Tue, 08 Dec 2026 02:11:32 GMT
RUN set -eux; 	apk add --no-cache iptables-legacy; 	mkdir -p /usr/local/sbin/.iptables-legacy; 	for f in 		iptables 		iptables-save 		iptables-restore 		ip6tables 		ip6tables-save 		ip6tables-restore 	; do 		b="$(command -v "${f/tables/tables-legacy}")"; 		"$b" --version; 		ln -svT "$b" "/usr/local/sbin/.iptables-legacy/$f"; 	done; 	export PATH="/usr/local/sbin/.iptables-legacy:$PATH"; 	iptables --version | grep legacy # buildkit
# Tue, 08 Dec 2026 02:11:32 GMT
RUN set -eux; 	addgroup -S dockremap; 	adduser -S -G dockremap dockremap; 	echo 'dockremap:165536:65536' >> /etc/subuid; 	echo 'dockremap:165536:65536' >> /etc/subgid # buildkit
# Tue, 08 Dec 2026 02:11:35 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.1.tgz'; 			sha256='061642059fa7f2ed9b2f04a327a951cff4249585cf04b2661c2a6539197c9962'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.1.tgz'; 			sha256='0a5d05059d3d82099a35ec7326120f4789f43b1b238ecc318242b178b986f09c'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.1.tgz'; 			sha256='64e904668b30def335d933d5318b6310927a90a68570073d81741af78e71b1fd'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.1.tgz'; 			sha256='a38c8a9ef6d17bce07499bfd3a3688542274769dc3b4f75c06ea2705fe65053e'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.1.tgz'; 			sha256='431f36bea426544239e95019e85a1d491b1b4817fd393fc5258fb2f000577791'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.1.tgz'; 			sha256='f30e9d9f642feaf4bc175d8c114f4b0bd4fa0032f2352ffbc1d3269592b9c6bf'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.1.tgz'; 			sha256='c161754580a9e74a8af85a78b9ee7c79a5971676c28113b88f117cafd8036728'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		--exclude 'docker/docker' 		--exclude 'docker/containerd' 	; 	rm docker.tgz; 		dockerd --version; 	ctr --version; 	runc --version # buildkit
# Tue, 08 Dec 2026 02:11:35 GMT
ENV DIND_COMMIT=8d9e3502aba39127e4d12196dae16d306f76993d
# Tue, 08 Dec 2026 02:11:35 GMT
RUN set -eux; 	wget -O /usr/local/bin/dind "https://raw.githubusercontent.com/moby/moby/${DIND_COMMIT}/hack/dind"; 	chmod +x /usr/local/bin/dind # buildkit
# Tue, 08 Dec 2026 02:11:35 GMT
COPY dockerd-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 02:11:35 GMT
VOLUME [/var/lib/docker]
# Tue, 08 Dec 2026 02:11:35 GMT
EXPOSE map[2375/tcp:{} 2376/tcp:{}]
# Tue, 08 Dec 2026 02:11:35 GMT
ENTRYPOINT ["dockerd-entrypoint.sh"]
# Tue, 08 Dec 2026 02:11:35 GMT
CMD []
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2d3569f3acb49d295ee8c4582e5d96e738087a39715b183b76974589db00f6a`  
		Last Modified: Tue, 08 Dec 2026 01:21:42 GMT  
		Size: 8.6 MB (8622677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:492840ea20aaf863089d5336e704c74c39a6fbc4fd417606c517349155e38d9c`  
		Last Modified: Tue, 08 Dec 2026 01:21:41 GMT  
		Size: 463.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:688b2353ae53ee0ccf80a50b3503685a64f9ec6724071485f31f8da0a739c5eb`  
		Last Modified: Tue, 08 Dec 2026 01:21:42 GMT  
		Size: 10.2 MB (10170699 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc8cf3cd2c219c43fa869feaa3f1e1ab8eaa2f94cb86e57afc73fac998cf7506`  
		Last Modified: Tue, 08 Dec 2026 01:21:42 GMT  
		Size: 21.7 MB (21735590 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1cacc4a01c756154c607582d5eab96a5091870f23eddb262ca594b0aaaece43`  
		Last Modified: Tue, 08 Dec 2026 01:21:43 GMT  
		Size: 10.7 MB (10743867 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4201eab487191efd6b01d8c645f17668f3874ef235eb41197888db751cd4935`  
		Last Modified: Tue, 08 Dec 2026 01:21:43 GMT  
		Size: 537.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad3f5f59b4d3e956cd012ac5157f19219bacd7f9b2566e6bbcc043ea6f0701cd`  
		Last Modified: Tue, 08 Dec 2026 01:21:43 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdfb4f270452a0116e9c8aa50b14b9e2195d15f5a8d7d5f5e3f7e26a3adc9579`  
		Last Modified: Tue, 08 Dec 2026 01:21:44 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78dca3e3b51a10f01d95378412fec66eb707cc3349c7bd6e106c70927e9ded3e`  
		Last Modified: Tue, 08 Dec 2026 02:11:43 GMT  
		Size: 1.8 MB (1750460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69d503ee1881dcbae3b27f88cdcc6e847679cedb68be0754ddbdfee5eab8b90a`  
		Last Modified: Tue, 08 Dec 2026 02:11:43 GMT  
		Size: 90.4 KB (90408 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33596506099169f9cfcee3f6291d4cc48986f0fc673dcfe1fccde04db568815c`  
		Last Modified: Tue, 08 Dec 2026 02:11:43 GMT  
		Size: 1.0 KB (1016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93c3071a84246408d71445d73c03cd23a184cdd3958ce7ad7e545be58506df06`  
		Last Modified: Tue, 08 Dec 2026 02:11:45 GMT  
		Size: 49.2 MB (49248835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:025f4ba8bafb95104c0027e15812eeda84d71f106de9b7c2cfe4cb8e43146b4a`  
		Last Modified: Tue, 08 Dec 2026 02:11:44 GMT  
		Size: 1.7 KB (1692 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b272da4933df56c2b872d8e3eddee78c7647b70e5de1424d4941704f331e27c5`  
		Last Modified: Tue, 08 Dec 2026 02:11:45 GMT  
		Size: 3.4 KB (3370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind` - unknown; unknown

```console
$ docker pull docker@sha256:b26c9c9e20cf3639556d5289d092398d2858d78c30d0ddb78e31b57a98219c47
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.6 KB (37570 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a0ab8d7f4d951ac4d57da60a1b62b45a0ccd72b738c5ef37d08744db4bbf4fb`

```dockerfile
```

-	Layers:
	-	`sha256:07f21c4538c620642ca4769c16ef452658d91b8cf41715d77e2438e41cba46fe`  
		Last Modified: Tue, 08 Dec 2026 02:11:43 GMT  
		Size: 37.6 KB (37570 bytes)  
		MIME: application/vnd.in-toto+json

### `docker:29-dind` - linux; ppc64le

```console
$ docker pull docker@sha256:a0260583b5fe94bd244202de6ddd370ff8f466a2a6ada07bc82b793d8325a5f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **107.4 MB (107386441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbe5976180e62bc9eb5b6712aace95128bc76112d360d417bafd424fa0388ef1`
-	Entrypoint: `["dockerd-entrypoint.sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 05:00:42 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Tue, 08 Dec 2026 05:00:42 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Tue, 08 Dec 2026 05:00:43 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Tue, 08 Dec 2026 05:00:51 GMT
ENV DOCKER_VERSION=29.10.1
# Tue, 08 Dec 2026 05:00:51 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.1.tgz'; 			sha256='061642059fa7f2ed9b2f04a327a951cff4249585cf04b2661c2a6539197c9962'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.1.tgz'; 			sha256='0a5d05059d3d82099a35ec7326120f4789f43b1b238ecc318242b178b986f09c'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.1.tgz'; 			sha256='64e904668b30def335d933d5318b6310927a90a68570073d81741af78e71b1fd'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.1.tgz'; 			sha256='a38c8a9ef6d17bce07499bfd3a3688542274769dc3b4f75c06ea2705fe65053e'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.1.tgz'; 			sha256='431f36bea426544239e95019e85a1d491b1b4817fd393fc5258fb2f000577791'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.1.tgz'; 			sha256='f30e9d9f642feaf4bc175d8c114f4b0bd4fa0032f2352ffbc1d3269592b9c6bf'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.1.tgz'; 			sha256='c161754580a9e74a8af85a78b9ee7c79a5971676c28113b88f117cafd8036728'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Tue, 08 Dec 2026 05:00:51 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Tue, 08 Dec 2026 05:00:54 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Tue, 08 Dec 2026 05:00:54 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Tue, 08 Dec 2026 05:00:57 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64'; 			sha256='cf2713394ca63900da5d00e0be12045634cea93a504e1ab2f2ae24eed7f2d359'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv6'; 			sha256='bcd23bb30aa1743fd88600b9536dd042395ec148aa19abb6752f91e93894a4a0'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv7'; 			sha256='33e4ffe998e3aee4bedeac7d1a4546c8937ecf9d87aa377860efd1591c19245f'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-aarch64'; 			sha256='e169103deb35aa6633a78eca0a2a0658275d573dd689a33c839c71badfa00cce'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-ppc64le'; 			sha256='fc16a478948229883ef48c46347dd34ccf5d27475744c42d39f3e08182dece8c'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-riscv64'; 			sha256='6b1021a5d4676ec4bc039926c1bfb4489fa986b74f385cf7d0baf76f71b5d2e2'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-s390x'; 			sha256='79ae688c1275925fa8931a58912b7bd7c25953c0b7d0b2382b219f8e40d7b62e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Tue, 08 Dec 2026 05:00:57 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Tue, 08 Dec 2026 05:00:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 05:00:57 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Tue, 08 Dec 2026 05:00:58 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Tue, 08 Dec 2026 05:00:58 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 05:00:58 GMT
CMD ["sh"]
# Tue, 08 Dec 2026 06:40:11 GMT
RUN set -eux; 	apk add --no-cache 		ip6tables 		iptables 		openssl 		pigz 		shadow-uidmap 		xz 	; # buildkit
# Tue, 08 Dec 2026 06:40:12 GMT
RUN set -eux; 	apk add --no-cache iptables-legacy; 	mkdir -p /usr/local/sbin/.iptables-legacy; 	for f in 		iptables 		iptables-save 		iptables-restore 		ip6tables 		ip6tables-save 		ip6tables-restore 	; do 		b="$(command -v "${f/tables/tables-legacy}")"; 		"$b" --version; 		ln -svT "$b" "/usr/local/sbin/.iptables-legacy/$f"; 	done; 	export PATH="/usr/local/sbin/.iptables-legacy:$PATH"; 	iptables --version | grep legacy # buildkit
# Tue, 08 Dec 2026 06:40:13 GMT
RUN set -eux; 	addgroup -S dockremap; 	adduser -S -G dockremap dockremap; 	echo 'dockremap:165536:65536' >> /etc/subuid; 	echo 'dockremap:165536:65536' >> /etc/subgid # buildkit
# Tue, 08 Dec 2026 06:40:18 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.1.tgz'; 			sha256='061642059fa7f2ed9b2f04a327a951cff4249585cf04b2661c2a6539197c9962'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.1.tgz'; 			sha256='0a5d05059d3d82099a35ec7326120f4789f43b1b238ecc318242b178b986f09c'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.1.tgz'; 			sha256='64e904668b30def335d933d5318b6310927a90a68570073d81741af78e71b1fd'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.1.tgz'; 			sha256='a38c8a9ef6d17bce07499bfd3a3688542274769dc3b4f75c06ea2705fe65053e'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.1.tgz'; 			sha256='431f36bea426544239e95019e85a1d491b1b4817fd393fc5258fb2f000577791'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.1.tgz'; 			sha256='f30e9d9f642feaf4bc175d8c114f4b0bd4fa0032f2352ffbc1d3269592b9c6bf'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.1.tgz'; 			sha256='c161754580a9e74a8af85a78b9ee7c79a5971676c28113b88f117cafd8036728'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		--exclude 'docker/docker' 		--exclude 'docker/containerd' 	; 	rm docker.tgz; 		dockerd --version; 	ctr --version; 	runc --version # buildkit
# Tue, 08 Dec 2026 06:40:19 GMT
ENV DIND_COMMIT=8d9e3502aba39127e4d12196dae16d306f76993d
# Tue, 08 Dec 2026 06:40:19 GMT
RUN set -eux; 	wget -O /usr/local/bin/dind "https://raw.githubusercontent.com/moby/moby/${DIND_COMMIT}/hack/dind"; 	chmod +x /usr/local/bin/dind # buildkit
# Tue, 08 Dec 2026 06:40:19 GMT
COPY dockerd-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 06:40:19 GMT
VOLUME [/var/lib/docker]
# Tue, 08 Dec 2026 06:40:19 GMT
EXPOSE map[2375/tcp:{} 2376/tcp:{}]
# Tue, 08 Dec 2026 06:40:19 GMT
ENTRYPOINT ["dockerd-entrypoint.sh"]
# Tue, 08 Dec 2026 06:40:19 GMT
CMD []
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c7dc73384f6b76bed470333f171ff0bb2f0773f919e0d6e5dfd512c7f14ad26`  
		Last Modified: Tue, 08 Dec 2026 05:01:10 GMT  
		Size: 9.0 MB (9024100 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:138db330333ab2cb7e79e466ae0fce449b1ff787bc95f9fe4d0ac03cf007e80b`  
		Last Modified: Tue, 08 Dec 2026 05:01:09 GMT  
		Size: 463.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58c6ad77e0a365b71b9da7522a41fbec9f250a01941259a482261f2cef006b0f`  
		Last Modified: Tue, 08 Dec 2026 05:01:10 GMT  
		Size: 10.2 MB (10202494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:029e8d62f16be52da7b1a78ab7ade6fc62df8f278ee9aeeaac4c89e24e8e4c5c`  
		Last Modified: Tue, 08 Dec 2026 05:01:11 GMT  
		Size: 21.8 MB (21776151 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:054f44d57bf2d07613a82718853166739cf60c07b866b18fe11d5a80fa265f89`  
		Last Modified: Tue, 08 Dec 2026 05:01:11 GMT  
		Size: 10.8 MB (10800224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d860e4335c0eeb7a1e4235c31526d0b8ed293a0721d09846bd83a56ea59b557e`  
		Last Modified: Tue, 08 Dec 2026 05:01:11 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b38ac31e586977e8e9adabba3e4f70cfbc7c105f9b45fe8e60db60e034716b78`  
		Last Modified: Tue, 08 Dec 2026 05:01:12 GMT  
		Size: 1.0 KB (1015 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bf448acf7c8403296dffc68483fcfa436b71c9cc1800bb6758dedd6942306b9`  
		Last Modified: Tue, 08 Dec 2026 05:01:12 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f3336665390ab930e3bdda8749b65aa2ac2cc9300a56d69d5e2f467cc63480a`  
		Last Modified: Tue, 08 Dec 2026 06:40:37 GMT  
		Size: 1.8 MB (1846392 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:805fae6865875c653d8277a2d9baf8bd1ce0b4675fb76ddeb4c538f43a6dfa9a`  
		Last Modified: Tue, 08 Dec 2026 06:40:37 GMT  
		Size: 92.3 KB (92260 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:234b765e2a22cb56d0d929ffc21013526ebbd6d6b7f742d8006603044e6f87d2`  
		Last Modified: Tue, 08 Dec 2026 06:40:37 GMT  
		Size: 1.0 KB (1017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5a84740510bd69497d2d3e4303ab8591b2dd37de573fff50c0e554ec07e00ff`  
		Last Modified: Tue, 08 Dec 2026 06:40:38 GMT  
		Size: 49.8 MB (49799358 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7a243c75565c5983a3b8a7e601780317a1c42e6a255451a70f36bce293e6652`  
		Last Modified: Tue, 08 Dec 2026 06:40:38 GMT  
		Size: 1.7 KB (1690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dc2cefb0a36a5d905468ec9c65140b23600bbea39e37258e8c200d08a9b8b9b`  
		Last Modified: Tue, 08 Dec 2026 06:40:38 GMT  
		Size: 3.4 KB (3371 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind` - unknown; unknown

```console
$ docker pull docker@sha256:b54cb8aaa14758e15eacd88ef46189ae8ec8a7bd1ed19ae1fc69585e86c85f27
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.4 KB (37422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0705529639a65f3c8c56f28710006a9da35034924bf27a0a3647f1a1014329b8`

```dockerfile
```

-	Layers:
	-	`sha256:5b113422b0900972a5fa8ce1b5e7acf12863f371c8c1fa532a23b28c3a54ce6b`  
		Last Modified: Tue, 08 Dec 2026 06:40:36 GMT  
		Size: 37.4 KB (37422 bytes)  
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
$ docker pull docker@sha256:01a5a88d15c1109beb36b4a9cfe60894e418f7ad83bfd67694cd8ce13e097d97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.0 MB (111994083 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f2cd19e27e0780cf0718f9ef144bc272c3369b7fa3c28e81c4956869803b49b`
-	Entrypoint: `["dockerd-entrypoint.sh"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:57:11 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Tue, 08 Dec 2026 01:57:11 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Tue, 08 Dec 2026 01:57:12 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Tue, 08 Dec 2026 01:57:18 GMT
ENV DOCKER_VERSION=29.10.1
# Tue, 08 Dec 2026 01:57:18 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.1.tgz'; 			sha256='061642059fa7f2ed9b2f04a327a951cff4249585cf04b2661c2a6539197c9962'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.1.tgz'; 			sha256='0a5d05059d3d82099a35ec7326120f4789f43b1b238ecc318242b178b986f09c'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.1.tgz'; 			sha256='64e904668b30def335d933d5318b6310927a90a68570073d81741af78e71b1fd'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.1.tgz'; 			sha256='a38c8a9ef6d17bce07499bfd3a3688542274769dc3b4f75c06ea2705fe65053e'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.1.tgz'; 			sha256='431f36bea426544239e95019e85a1d491b1b4817fd393fc5258fb2f000577791'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.1.tgz'; 			sha256='f30e9d9f642feaf4bc175d8c114f4b0bd4fa0032f2352ffbc1d3269592b9c6bf'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.1.tgz'; 			sha256='c161754580a9e74a8af85a78b9ee7c79a5971676c28113b88f117cafd8036728'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Tue, 08 Dec 2026 01:57:18 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Tue, 08 Dec 2026 01:57:22 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Tue, 08 Dec 2026 01:57:22 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Tue, 08 Dec 2026 01:57:28 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64'; 			sha256='cf2713394ca63900da5d00e0be12045634cea93a504e1ab2f2ae24eed7f2d359'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv6'; 			sha256='bcd23bb30aa1743fd88600b9536dd042395ec148aa19abb6752f91e93894a4a0'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv7'; 			sha256='33e4ffe998e3aee4bedeac7d1a4546c8937ecf9d87aa377860efd1591c19245f'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-aarch64'; 			sha256='e169103deb35aa6633a78eca0a2a0658275d573dd689a33c839c71badfa00cce'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-ppc64le'; 			sha256='fc16a478948229883ef48c46347dd34ccf5d27475744c42d39f3e08182dece8c'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-riscv64'; 			sha256='6b1021a5d4676ec4bc039926c1bfb4489fa986b74f385cf7d0baf76f71b5d2e2'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-s390x'; 			sha256='79ae688c1275925fa8931a58912b7bd7c25953c0b7d0b2382b219f8e40d7b62e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Tue, 08 Dec 2026 01:57:29 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Tue, 08 Dec 2026 01:57:30 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:57:30 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Tue, 08 Dec 2026 01:57:32 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Tue, 08 Dec 2026 01:57:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:57:32 GMT
CMD ["sh"]
# Tue, 08 Dec 2026 02:45:22 GMT
RUN set -eux; 	apk add --no-cache 		ip6tables 		iptables 		openssl 		pigz 		shadow-uidmap 		xz 	; # buildkit
# Tue, 08 Dec 2026 02:45:25 GMT
RUN set -eux; 	apk add --no-cache iptables-legacy; 	mkdir -p /usr/local/sbin/.iptables-legacy; 	for f in 		iptables 		iptables-save 		iptables-restore 		ip6tables 		ip6tables-save 		ip6tables-restore 	; do 		b="$(command -v "${f/tables/tables-legacy}")"; 		"$b" --version; 		ln -svT "$b" "/usr/local/sbin/.iptables-legacy/$f"; 	done; 	export PATH="/usr/local/sbin/.iptables-legacy:$PATH"; 	iptables --version | grep legacy # buildkit
# Tue, 08 Dec 2026 02:45:29 GMT
RUN set -eux; 	addgroup -S dockremap; 	adduser -S -G dockremap dockremap; 	echo 'dockremap:165536:65536' >> /etc/subuid; 	echo 'dockremap:165536:65536' >> /etc/subgid # buildkit
# Tue, 08 Dec 2026 02:45:38 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.1.tgz'; 			sha256='061642059fa7f2ed9b2f04a327a951cff4249585cf04b2661c2a6539197c9962'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.1.tgz'; 			sha256='0a5d05059d3d82099a35ec7326120f4789f43b1b238ecc318242b178b986f09c'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.1.tgz'; 			sha256='64e904668b30def335d933d5318b6310927a90a68570073d81741af78e71b1fd'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.1.tgz'; 			sha256='a38c8a9ef6d17bce07499bfd3a3688542274769dc3b4f75c06ea2705fe65053e'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.1.tgz'; 			sha256='431f36bea426544239e95019e85a1d491b1b4817fd393fc5258fb2f000577791'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.1.tgz'; 			sha256='f30e9d9f642feaf4bc175d8c114f4b0bd4fa0032f2352ffbc1d3269592b9c6bf'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.1.tgz'; 			sha256='c161754580a9e74a8af85a78b9ee7c79a5971676c28113b88f117cafd8036728'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		--exclude 'docker/docker' 		--exclude 'docker/containerd' 	; 	rm docker.tgz; 		dockerd --version; 	ctr --version; 	runc --version # buildkit
# Tue, 08 Dec 2026 02:45:39 GMT
ENV DIND_COMMIT=8d9e3502aba39127e4d12196dae16d306f76993d
# Tue, 08 Dec 2026 02:45:39 GMT
RUN set -eux; 	wget -O /usr/local/bin/dind "https://raw.githubusercontent.com/moby/moby/${DIND_COMMIT}/hack/dind"; 	chmod +x /usr/local/bin/dind # buildkit
# Tue, 08 Dec 2026 02:45:41 GMT
COPY dockerd-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 02:45:41 GMT
VOLUME [/var/lib/docker]
# Tue, 08 Dec 2026 02:45:41 GMT
EXPOSE map[2375/tcp:{} 2376/tcp:{}]
# Tue, 08 Dec 2026 02:45:41 GMT
ENTRYPOINT ["dockerd-entrypoint.sh"]
# Tue, 08 Dec 2026 02:45:41 GMT
CMD []
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d91606e45801594c3f4deb1ed32176618d124e954f0af25c7cbba26684f36bc`  
		Last Modified: Tue, 08 Dec 2026 01:58:09 GMT  
		Size: 8.9 MB (8862606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f819e1a5ce9bf5a8f0896226274f58f2aea1d8e18ae91c490ef0f7d24779feb`  
		Last Modified: Tue, 08 Dec 2026 01:58:07 GMT  
		Size: 463.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54edc77f9af5443f84a677f6365a0244278c5d2c253bbd865d2444ec1392bbfb`  
		Last Modified: Tue, 08 Dec 2026 01:58:09 GMT  
		Size: 10.9 MB (10878835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67beb9d95a7fa48c59ffb3408fc9e4b9fc265ed8b92603fccb86fc5fa25d4f64`  
		Last Modified: Tue, 08 Dec 2026 01:58:10 GMT  
		Size: 23.2 MB (23166814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a895231d0bf341ebcd84272355426a507ad352e8fe4fec02f768c066e24ba785`  
		Last Modified: Tue, 08 Dec 2026 01:58:10 GMT  
		Size: 11.5 MB (11461135 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d01438bb82a06d8b115cee248876366e17c1fa8f98cdeddb9fc72ba03b19c2d`  
		Last Modified: Tue, 08 Dec 2026 01:58:11 GMT  
		Size: 538.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4545890707a8e47cce4e0dacd1da0419576287bc14d60d8bdc16f87607624862`  
		Last Modified: Tue, 08 Dec 2026 01:58:11 GMT  
		Size: 1.0 KB (1013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07569a5b652588a3d857f400a651921ccbc729045e582f9747396919e94cb777`  
		Last Modified: Tue, 08 Dec 2026 01:58:12 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b77debcdd0386683d0d5570337b1d02c8f7bef03c0bff05ff9a4f41a3bb4da29`  
		Last Modified: Tue, 08 Dec 2026 02:46:11 GMT  
		Size: 1.7 MB (1665758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3699f0a30173b14ca5e40affee4be67d1ce6558dbfdf5bdec8d8310fb50b46e3`  
		Last Modified: Tue, 08 Dec 2026 02:46:11 GMT  
		Size: 84.4 KB (84401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6eaa94461a9563c1d08fafd613799bd04093ecc98ee3938c6dc71ac46fb25e7e`  
		Last Modified: Tue, 08 Dec 2026 02:46:11 GMT  
		Size: 1.0 KB (1021 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e19cbfd6d6c674beee830502d281a516ef2e096dad5ccccbea2889bf96c9e0ab`  
		Last Modified: Tue, 08 Dec 2026 02:46:14 GMT  
		Size: 52.1 MB (52136885 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:214a7f502fc3cde903fb5d0700e6fa02814acbdb13bbb4546dca45a5f3fa60be`  
		Last Modified: Tue, 08 Dec 2026 02:46:13 GMT  
		Size: 1.7 KB (1688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94c28e7a53b70e3ce0f3777bfcec9b6453c14021f12f998af32e385fc9d36eaf`  
		Last Modified: Tue, 08 Dec 2026 02:46:12 GMT  
		Size: 3.4 KB (3369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind` - unknown; unknown

```console
$ docker pull docker@sha256:910a7a8cd2e1a8c7ce88f567584eaedb3e3e8505aea9fd79fc4f4ee981d22cc0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.3 KB (37333 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7f671ca8253d0ee65aadeb4b828388730d982ca5c1a12c888bb1e33411321e2c`

```dockerfile
```

-	Layers:
	-	`sha256:a591b782f36e633c70942cf9a5281fcb320bd16345dbda44742dfc37472de131`  
		Last Modified: Tue, 08 Dec 2026 02:46:11 GMT  
		Size: 37.3 KB (37333 bytes)  
		MIME: application/vnd.in-toto+json
