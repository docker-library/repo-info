## `docker:29-dind-rootless`

```console
$ docker pull docker@sha256:d12e914c6dbd549c4aa73d88ea64636cedce7e5b1320d89021f73a1a10774745
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `docker:29-dind-rootless` - linux; amd64

```console
$ docker pull docker@sha256:9b03e0646a960f3630a0b7a58acab7519c98e2fbe54e08cb0efe134ade34549d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.8 MB (131751199 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c9a1548cc170d769c5f6aa6fd08113ce365f40e458522832aaaf9055b28830b`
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
# Tue, 08 Dec 2026 03:10:53 GMT
RUN apk add --no-cache iproute2 fuse-overlayfs slirp4netns # buildkit
# Tue, 08 Dec 2026 03:10:53 GMT
RUN mkdir /run/user && chmod 1777 /run/user # buildkit
# Tue, 08 Dec 2026 03:10:53 GMT
RUN set -eux; 	adduser -h /home/rootless -g 'Rootless' -D -u 1000 rootless; 	echo 'rootless:100000:65536' >> /etc/subuid; 	echo 'rootless:100000:65536' >> /etc/subgid # buildkit
# Tue, 08 Dec 2026 03:10:54 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-rootless-extras-29.10.1.tgz'; 			sha256='11eb5fa9a88e5971e71713aa277dbd916b7d368c6625844cacffa1c42b8df60c'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-rootless-extras-29.10.1.tgz'; 			sha256='9b677eb3bb0ce21c4e6aae3e44678309250f1aa6fbc95f66a94de7b88b04e45b'; 			;; 		*) echo >&2 "error: unsupported 'rootless.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'rootless.tgz' "$url"; 		tar --extract 		--file rootless.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		'docker-rootless-extras/rootlesskit' 	; 	rm rootless.tgz; 		rootlesskit --version # buildkit
# Tue, 08 Dec 2026 03:10:54 GMT
RUN set -eux; 	mkdir -p /home/rootless/.local/share/docker; 	chown -R rootless:rootless /home/rootless/.local/share/docker # buildkit
# Tue, 08 Dec 2026 03:10:54 GMT
VOLUME [/home/rootless/.local/share/docker]
# Tue, 08 Dec 2026 03:10:54 GMT
USER rootless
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
	-	`sha256:81f56a9c94d83d7a37e9b1efd5e200c368efeadc7b63e14b8d47af34f68d0b47`  
		Last Modified: Tue, 08 Dec 2026 03:10:59 GMT  
		Size: 3.7 MB (3651700 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a25eabb0441f2b72af79a3d37738f1cf79cb461cce0229f8f3e8ae80b655c74`  
		Last Modified: Tue, 08 Dec 2026 03:10:59 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:116b9a77efe02bbd27ff128c8402864b637024e0f05970539e27b8858c5b3192`  
		Last Modified: Tue, 08 Dec 2026 03:10:59 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6802412d6811d332cd344aa6e5ad0442c0e8f3a44b5b6e4313302ed9bfe8a9b5`  
		Last Modified: Tue, 08 Dec 2026 03:11:00 GMT  
		Size: 12.7 MB (12699925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1dbaa02b279b9f4afc0dade29cbe269ae9b5987daf428d3ed1f12d4777d98e9`  
		Last Modified: Tue, 08 Dec 2026 03:11:00 GMT  
		Size: 189.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind-rootless` - unknown; unknown

```console
$ docker pull docker@sha256:ddf65871686755c786daa0f15dad912bb446b434ff6f36c886d9342e589a9e42
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.0 KB (30962 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d991eb903d55967d5472bce1f04211072a99b637ff3f04df0e49a4194ec86874`

```dockerfile
```

-	Layers:
	-	`sha256:4b31b369e5bdac01bb8509e9fd2395d6316b7322e8b8865503ee92dab8aa77ff`  
		Last Modified: Tue, 08 Dec 2026 03:10:59 GMT  
		Size: 31.0 KB (30962 bytes)  
		MIME: application/vnd.in-toto+json

### `docker:29-dind-rootless` - linux; arm64 variant v8

```console
$ docker pull docker@sha256:6b259d0a3b1ef7ebe094330b6baabc38514fa8050b00686868d7c041f6a23212
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.0 MB (121950868 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1da7d17364c221db0ddc258f0a50c0e45150086b329030e2ad8768a2bb02e8a1`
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
# Tue, 08 Dec 2026 03:10:46 GMT
RUN apk add --no-cache iproute2 fuse-overlayfs slirp4netns # buildkit
# Tue, 08 Dec 2026 03:10:46 GMT
RUN mkdir /run/user && chmod 1777 /run/user # buildkit
# Tue, 08 Dec 2026 03:10:46 GMT
RUN set -eux; 	adduser -h /home/rootless -g 'Rootless' -D -u 1000 rootless; 	echo 'rootless:100000:65536' >> /etc/subuid; 	echo 'rootless:100000:65536' >> /etc/subgid # buildkit
# Tue, 08 Dec 2026 03:10:47 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-rootless-extras-29.10.1.tgz'; 			sha256='11eb5fa9a88e5971e71713aa277dbd916b7d368c6625844cacffa1c42b8df60c'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-rootless-extras-29.10.1.tgz'; 			sha256='9b677eb3bb0ce21c4e6aae3e44678309250f1aa6fbc95f66a94de7b88b04e45b'; 			;; 		*) echo >&2 "error: unsupported 'rootless.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'rootless.tgz' "$url"; 		tar --extract 		--file rootless.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		'docker-rootless-extras/rootlesskit' 	; 	rm rootless.tgz; 		rootlesskit --version # buildkit
# Tue, 08 Dec 2026 03:10:47 GMT
RUN set -eux; 	mkdir -p /home/rootless/.local/share/docker; 	chown -R rootless:rootless /home/rootless/.local/share/docker # buildkit
# Tue, 08 Dec 2026 03:10:47 GMT
VOLUME [/home/rootless/.local/share/docker]
# Tue, 08 Dec 2026 03:10:47 GMT
USER rootless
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
	-	`sha256:03f752173b689c3ba41a422308e46f42267a470e069f833083444a5de0782df7`  
		Last Modified: Tue, 08 Dec 2026 03:10:52 GMT  
		Size: 3.6 MB (3619794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc5aec540d12d546d9fb0e201e61692ba857e18295eaa549b72973d4e5f2338c`  
		Last Modified: Tue, 08 Dec 2026 03:10:52 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1883d693e4276eb3137d8986ace7088d4ad058357437e58a01fc12e7454170bd`  
		Last Modified: Tue, 08 Dec 2026 03:10:52 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f015f622b271132cf5d9a3975929c0579b7911c9c8556992a4f4a2fa42d27f3b`  
		Last Modified: Tue, 08 Dec 2026 03:10:53 GMT  
		Size: 11.8 MB (11753631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59bd6a891533b5faa455fb438ab817b3ed8bc0feee2bc6db27dde0e8f10e9a95`  
		Last Modified: Tue, 08 Dec 2026 03:10:53 GMT  
		Size: 189.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind-rootless` - unknown; unknown

```console
$ docker pull docker@sha256:48e2cdc0a417df5c40a7fa635da8b84d89a42285959af2cef4278445539aa672
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.1 KB (31126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34e3f35d119c134c39938b82986fd3cde1287603ff21de7456b9adf08c340694`

```dockerfile
```

-	Layers:
	-	`sha256:9230d8057db0022a41219719a81bbb92cf271a49c93562455ff686a1f674408f`  
		Last Modified: Tue, 08 Dec 2026 03:10:52 GMT  
		Size: 31.1 KB (31126 bytes)  
		MIME: application/vnd.in-toto+json
