<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `chronograf`

-	[`chronograf:1.10`](#chronograf110)
-	[`chronograf:1.10-alpine`](#chronograf110-alpine)
-	[`chronograf:1.10.9`](#chronograf1109)
-	[`chronograf:1.10.9-alpine`](#chronograf1109-alpine)
-	[`chronograf:1.11`](#chronograf111)
-	[`chronograf:1.11-alpine`](#chronograf111-alpine)
-	[`chronograf:1.11.9`](#chronograf1119)
-	[`chronograf:1.11.9-alpine`](#chronograf1119-alpine)
-	[`chronograf:alpine`](#chronografalpine)
-	[`chronograf:latest`](#chronograflatest)

## `chronograf:1.10`

```console
$ docker pull chronograf@sha256:3f54e367506f6809bb60be7fddc78e2b25f9abbd706b910d0b3a033c5c8369d4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `chronograf:1.10` - linux; amd64

```console
$ docker pull chronograf@sha256:bda5aade6abcc2d1ff66ae12c3e7b5397b538c993d17c189b07d09bf167c3bef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **84.8 MB (84844703 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ca2ef134e67047e7abb7f97d74a1bf171f8a4439ad7cbacbd918480d198944b`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:19 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Tue, 24 Nov 2026 04:39:25 GMT
ENV CHRONOGRAF_VERSION=1.10.9
# Tue, 24 Nov 2026 04:39:25 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Tue, 24 Nov 2026 04:39:25 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Tue, 24 Nov 2026 04:39:25 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Tue, 24 Nov 2026 04:39:25 GMT
EXPOSE map[8888/tcp:{}]
# Tue, 24 Nov 2026 04:39:25 GMT
VOLUME [/var/lib/chronograf]
# Tue, 24 Nov 2026 04:39:25 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 04:39:25 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 04:39:25 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76ec56dd893cee1b9c88048d28a885301f567c075d58e949d250c6d252c581b6`  
		Last Modified: Tue, 24 Nov 2026 04:39:36 GMT  
		Size: 7.7 MB (7704273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:692e11b0e86ae446e6605d07031852ca869062b7d825a549434447254a01857b`  
		Last Modified: Tue, 24 Nov 2026 04:39:37 GMT  
		Size: 48.9 MB (48868016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed7b6daf516bb30844294c23867a4a2c41a3c81584e93ce643d6488fbce346ee`  
		Last Modified: Tue, 24 Nov 2026 04:39:35 GMT  
		Size: 12.2 KB (12241 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3ad79af3b47f1b0718d1fc29bb245ee2d4789fbc9ace40439572d56c19620e4`  
		Last Modified: Tue, 24 Nov 2026 04:39:35 GMT  
		Size: 11.9 KB (11898 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99b770210b64eddb14abbaf9573a128e813d74d0e8ba4f60a8f88f9ae4aa64d6`  
		Last Modified: Tue, 24 Nov 2026 04:39:36 GMT  
		Size: 315.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.10` - unknown; unknown

```console
$ docker pull chronograf@sha256:29978d629de5e64469b842fa67cf8236ee708726173606435777ba8a7a1920bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2875329 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7319561eb658993f8cb24eb409b4846bda9ba2226be9fb74abddcef0cee5f3fb`

```dockerfile
```

-	Layers:
	-	`sha256:0549827ca9478e371811b24131e615e48b5add2aa2d1f7471ba74da5d5bf44c8`  
		Last Modified: Tue, 24 Nov 2026 04:39:35 GMT  
		Size: 2.9 MB (2859550 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:10216490fc98d758d235a0974053bfb2cca8cba4a2cb12a129594df7a1838004`  
		Last Modified: Tue, 24 Nov 2026 04:39:35 GMT  
		Size: 15.8 KB (15779 bytes)  
		MIME: application/vnd.in-toto+json

### `chronograf:1.10` - linux; arm variant v7

```console
$ docker pull chronograf@sha256:9b739a0180c0a3e7f92357de1fa8d8c504e8cb61b5365441ee595ccaf2539644
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **76.6 MB (76637054 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:117c07a479e6d290fbfd16c87fe0f3592d40aa0a86df9a7bc275ffccd64e3667`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:16:12 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Tue, 24 Nov 2026 05:16:19 GMT
ENV CHRONOGRAF_VERSION=1.10.9
# Tue, 24 Nov 2026 05:16:19 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Tue, 24 Nov 2026 05:16:19 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Tue, 24 Nov 2026 05:16:19 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Tue, 24 Nov 2026 05:16:19 GMT
EXPOSE map[8888/tcp:{}]
# Tue, 24 Nov 2026 05:16:19 GMT
VOLUME [/var/lib/chronograf]
# Tue, 24 Nov 2026 05:16:19 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 05:16:19 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 05:16:19 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ea8159fa902ac08e7003fe1863393c59d0848589ce35a3bc30977baede647ad`  
		Last Modified: Tue, 24 Nov 2026 05:16:30 GMT  
		Size: 6.3 MB (6331771 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7bf46a1b44e3d4a1490b7c3b06574137b4357affe62aeb25a71ec24911ddf40`  
		Last Modified: Tue, 24 Nov 2026 05:16:31 GMT  
		Size: 46.3 MB (46319492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e586ee6eff5c963883419b7299f8d755074b9de47bb0bbdd3c71ad17142e181`  
		Last Modified: Tue, 24 Nov 2026 05:16:30 GMT  
		Size: 12.2 KB (12243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c4abc0ddbbbe0b8da980cf0b81703e0fc311dde6c4ef9d2fbc9059dbf74d42d`  
		Last Modified: Tue, 24 Nov 2026 05:16:30 GMT  
		Size: 11.9 KB (11902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d0c2df1fe79fc622e97d3a8ee752f2137597d2925c1cc7c943b218e5a12db53`  
		Last Modified: Tue, 24 Nov 2026 05:16:31 GMT  
		Size: 316.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.10` - unknown; unknown

```console
$ docker pull chronograf@sha256:6a6ebaf3a8e73c1adbceccc886a1e375de890103e5cd39961c4a32ab1a378e37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2877695 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc96e15397f29ba6bed9f036e9899182117ef65f6874a87d7b528931ce3f6952`

```dockerfile
```

-	Layers:
	-	`sha256:cce8b5ac8c343b5203ae085c8bb266bc270e9dda025ab902403cc902b0332ded`  
		Last Modified: Tue, 24 Nov 2026 05:16:30 GMT  
		Size: 2.9 MB (2861839 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c9fc03d136054810f5fb5604f010ea6ad00cdcdaee4bbb9d195987f43c050eb`  
		Last Modified: Tue, 24 Nov 2026 05:16:30 GMT  
		Size: 15.9 KB (15856 bytes)  
		MIME: application/vnd.in-toto+json

### `chronograf:1.10` - linux; arm64 variant v8

```console
$ docker pull chronograf@sha256:7a1ffa727b0f6ccc4750e456143084c1a3426d3bd825953edc99772213907d3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.7 MB (81693398 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3161c24bc001fe514c108e9704ece0164a401334e830a989c3e1591c6377b10`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:43:42 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Tue, 24 Nov 2026 04:43:49 GMT
ENV CHRONOGRAF_VERSION=1.10.9
# Tue, 24 Nov 2026 04:43:49 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Tue, 24 Nov 2026 04:43:49 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Tue, 24 Nov 2026 04:43:49 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Tue, 24 Nov 2026 04:43:49 GMT
EXPOSE map[8888/tcp:{}]
# Tue, 24 Nov 2026 04:43:49 GMT
VOLUME [/var/lib/chronograf]
# Tue, 24 Nov 2026 04:43:49 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 04:43:49 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 04:43:49 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:612382e2fcd9a53dca72119213826c57c8ac0e15670f48f847d32a47fc12ac0e`  
		Last Modified: Tue, 24 Nov 2026 04:44:00 GMT  
		Size: 7.5 MB (7515242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:711fbf3e46a0055ec9aa1206925b7fb157c25781c2fef4a94a9a630315a4a4e5`  
		Last Modified: Tue, 24 Nov 2026 04:44:02 GMT  
		Size: 46.0 MB (46009386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d157684855a2ba6500248aad8d126dc21a7dacc11ed043cfc22081a045120752`  
		Last Modified: Tue, 24 Nov 2026 04:44:00 GMT  
		Size: 12.2 KB (12246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d359b215412904d00c28e30631f7762d315cc7ea0b5bdbebde338772c42c9fa2`  
		Last Modified: Tue, 24 Nov 2026 04:44:00 GMT  
		Size: 11.9 KB (11904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4486cfa3036fcd7087780e29d2488e1c5b019b09115d57175ed0140542e30781`  
		Last Modified: Tue, 24 Nov 2026 04:44:01 GMT  
		Size: 315.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.10` - unknown; unknown

```console
$ docker pull chronograf@sha256:117755ab309ab1157fb63b20d8c5a6cad62a694c1e619d5025b86d50dc298760
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2875684 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:96c479253d5e1fb869a92bf6465be21741e104a0ec070e4275b686a6ef0cf42b`

```dockerfile
```

-	Layers:
	-	`sha256:a636cf7a7bd7b1affbe55faaa6ae02eee77d06dead0bbc79173feb92841289ec`  
		Last Modified: Tue, 24 Nov 2026 04:44:00 GMT  
		Size: 2.9 MB (2859811 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4f40133a5ee2abb52f6b14e1cb4708ab293b401b79c66cbe97c6ee5ba1a23af6`  
		Last Modified: Tue, 24 Nov 2026 04:44:00 GMT  
		Size: 15.9 KB (15873 bytes)  
		MIME: application/vnd.in-toto+json

## `chronograf:1.10-alpine`

```console
$ docker pull chronograf@sha256:b4cd9a0e90f7b5af40fadb67b9c1b9d72522316456d6b58428ae3e3534fa9b40
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `chronograf:1.10-alpine` - linux; amd64

```console
$ docker pull chronograf@sha256:d73b93f7cef1f02ae244964898627538904fd6ae65ca94bb55f5997ea16e343a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.4 MB (36361089 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0ffb216d4bda8b42da0dfa48c243db50ccf424754ccfb9f8d0fff8c54a229f1`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:16:56 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Thu, 05 Nov 2026 19:16:57 GMT
RUN apk add --no-cache ca-certificates setpriv &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:17:03 GMT
ENV CHRONOGRAF_VERSION=1.10.9
# Thu, 05 Nov 2026 19:17:03 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/chronograf/releases/chronograf-${CHRONOGRAF_VERSION}-static_linux_amd64.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/chronograf/releases/chronograf-${CHRONOGRAF_VERSION}-static_linux_amd64.tar.gz &&     gpg --batch --verify chronograf-${CHRONOGRAF_VERSION}-static_linux_amd64.tar.gz.asc chronograf-${CHRONOGRAF_VERSION}-static_linux_amd64.tar.gz &&     mkdir -p /usr/src &&     tar -C /usr/src -xzf chronograf-${CHRONOGRAF_VERSION}-static_linux_amd64.tar.gz &&     rm -f /usr/src/chronograf-*/chronograf.conf &&     chmod +x /usr/src/chronograf-*/* &&     cp -a /usr/src/chronograf-*/* /usr/bin/ &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S chronograf &&     adduser -S chronograf -G chronograf &&     mkdir -m 0750 -p /var/lib/chronograf &&     chown chronograf:chronograf /var/lib/chronograf # buildkit
# Thu, 05 Nov 2026 19:17:03 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Thu, 05 Nov 2026 19:17:03 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Thu, 05 Nov 2026 19:17:03 GMT
EXPOSE map[8888/tcp:{}]
# Thu, 05 Nov 2026 19:17:03 GMT
VOLUME [/var/lib/chronograf]
# Thu, 05 Nov 2026 19:17:03 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:17:03 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 05 Nov 2026 19:17:03 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8d0b430127862f02e871c296054998ef40b26a469b15eaae2018b23d2f6d22d`  
		Last Modified: Thu, 05 Nov 2026 19:17:12 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e8526706d0ae0ec8d1772520d6d093c4b9cea9cba72cd63ee4d4e7f83292b86`  
		Last Modified: Thu, 05 Nov 2026 19:17:12 GMT  
		Size: 293.8 KB (293839 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e040aec9df10a353cd84090cd082c07aa2ab66ce42934e0c443eef25dce6705a`  
		Last Modified: Thu, 05 Nov 2026 19:17:13 GMT  
		Size: 32.2 MB (32188860 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3389750953ff8e626b7f36363878efecf575957dfaf9cd4b1cae9ab0666407b`  
		Last Modified: Thu, 05 Nov 2026 19:17:12 GMT  
		Size: 12.2 KB (12231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06c5a2cc4df0e2e04a74b498986e38001cf5ee8d9efe1116ed71ae559c1ffbce`  
		Last Modified: Thu, 05 Nov 2026 19:17:13 GMT  
		Size: 11.9 KB (11894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:326912d7e0da03ea6a5dfb9b4dd064fdc70c3bed680e5947e17be4149f775404`  
		Last Modified: Thu, 05 Nov 2026 19:17:13 GMT  
		Size: 313.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.10-alpine` - unknown; unknown

```console
$ docker pull chronograf@sha256:13d24eb02dff4f6c73c9599a678533f74f5d7fae1c0c1e6e27799b4b57a9f5ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.9 KB (251939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df16e5befe3dc11b81406754dedc3afff2f5d6223bb47447baf986ece658ba28`

```dockerfile
```

-	Layers:
	-	`sha256:914a46ae8fcfcb42e7a11b859b87637f427f618a6e0164b8fa82fc0adf8b6057`  
		Last Modified: Thu, 05 Nov 2026 19:17:12 GMT  
		Size: 234.4 KB (234433 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1f68adfe934afe58bd6ac08cb1efb15365726433d82eb8cc992e3b4064e93690`  
		Last Modified: Thu, 05 Nov 2026 19:17:12 GMT  
		Size: 17.5 KB (17506 bytes)  
		MIME: application/vnd.in-toto+json

## `chronograf:1.10.9`

```console
$ docker pull chronograf@sha256:3f54e367506f6809bb60be7fddc78e2b25f9abbd706b910d0b3a033c5c8369d4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `chronograf:1.10.9` - linux; amd64

```console
$ docker pull chronograf@sha256:bda5aade6abcc2d1ff66ae12c3e7b5397b538c993d17c189b07d09bf167c3bef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **84.8 MB (84844703 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ca2ef134e67047e7abb7f97d74a1bf171f8a4439ad7cbacbd918480d198944b`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:19 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Tue, 24 Nov 2026 04:39:25 GMT
ENV CHRONOGRAF_VERSION=1.10.9
# Tue, 24 Nov 2026 04:39:25 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Tue, 24 Nov 2026 04:39:25 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Tue, 24 Nov 2026 04:39:25 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Tue, 24 Nov 2026 04:39:25 GMT
EXPOSE map[8888/tcp:{}]
# Tue, 24 Nov 2026 04:39:25 GMT
VOLUME [/var/lib/chronograf]
# Tue, 24 Nov 2026 04:39:25 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 04:39:25 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 04:39:25 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76ec56dd893cee1b9c88048d28a885301f567c075d58e949d250c6d252c581b6`  
		Last Modified: Tue, 24 Nov 2026 04:39:36 GMT  
		Size: 7.7 MB (7704273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:692e11b0e86ae446e6605d07031852ca869062b7d825a549434447254a01857b`  
		Last Modified: Tue, 24 Nov 2026 04:39:37 GMT  
		Size: 48.9 MB (48868016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed7b6daf516bb30844294c23867a4a2c41a3c81584e93ce643d6488fbce346ee`  
		Last Modified: Tue, 24 Nov 2026 04:39:35 GMT  
		Size: 12.2 KB (12241 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3ad79af3b47f1b0718d1fc29bb245ee2d4789fbc9ace40439572d56c19620e4`  
		Last Modified: Tue, 24 Nov 2026 04:39:35 GMT  
		Size: 11.9 KB (11898 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99b770210b64eddb14abbaf9573a128e813d74d0e8ba4f60a8f88f9ae4aa64d6`  
		Last Modified: Tue, 24 Nov 2026 04:39:36 GMT  
		Size: 315.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.10.9` - unknown; unknown

```console
$ docker pull chronograf@sha256:29978d629de5e64469b842fa67cf8236ee708726173606435777ba8a7a1920bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2875329 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7319561eb658993f8cb24eb409b4846bda9ba2226be9fb74abddcef0cee5f3fb`

```dockerfile
```

-	Layers:
	-	`sha256:0549827ca9478e371811b24131e615e48b5add2aa2d1f7471ba74da5d5bf44c8`  
		Last Modified: Tue, 24 Nov 2026 04:39:35 GMT  
		Size: 2.9 MB (2859550 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:10216490fc98d758d235a0974053bfb2cca8cba4a2cb12a129594df7a1838004`  
		Last Modified: Tue, 24 Nov 2026 04:39:35 GMT  
		Size: 15.8 KB (15779 bytes)  
		MIME: application/vnd.in-toto+json

### `chronograf:1.10.9` - linux; arm variant v7

```console
$ docker pull chronograf@sha256:9b739a0180c0a3e7f92357de1fa8d8c504e8cb61b5365441ee595ccaf2539644
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **76.6 MB (76637054 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:117c07a479e6d290fbfd16c87fe0f3592d40aa0a86df9a7bc275ffccd64e3667`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:16:12 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Tue, 24 Nov 2026 05:16:19 GMT
ENV CHRONOGRAF_VERSION=1.10.9
# Tue, 24 Nov 2026 05:16:19 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Tue, 24 Nov 2026 05:16:19 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Tue, 24 Nov 2026 05:16:19 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Tue, 24 Nov 2026 05:16:19 GMT
EXPOSE map[8888/tcp:{}]
# Tue, 24 Nov 2026 05:16:19 GMT
VOLUME [/var/lib/chronograf]
# Tue, 24 Nov 2026 05:16:19 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 05:16:19 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 05:16:19 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ea8159fa902ac08e7003fe1863393c59d0848589ce35a3bc30977baede647ad`  
		Last Modified: Tue, 24 Nov 2026 05:16:30 GMT  
		Size: 6.3 MB (6331771 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7bf46a1b44e3d4a1490b7c3b06574137b4357affe62aeb25a71ec24911ddf40`  
		Last Modified: Tue, 24 Nov 2026 05:16:31 GMT  
		Size: 46.3 MB (46319492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e586ee6eff5c963883419b7299f8d755074b9de47bb0bbdd3c71ad17142e181`  
		Last Modified: Tue, 24 Nov 2026 05:16:30 GMT  
		Size: 12.2 KB (12243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c4abc0ddbbbe0b8da980cf0b81703e0fc311dde6c4ef9d2fbc9059dbf74d42d`  
		Last Modified: Tue, 24 Nov 2026 05:16:30 GMT  
		Size: 11.9 KB (11902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d0c2df1fe79fc622e97d3a8ee752f2137597d2925c1cc7c943b218e5a12db53`  
		Last Modified: Tue, 24 Nov 2026 05:16:31 GMT  
		Size: 316.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.10.9` - unknown; unknown

```console
$ docker pull chronograf@sha256:6a6ebaf3a8e73c1adbceccc886a1e375de890103e5cd39961c4a32ab1a378e37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2877695 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc96e15397f29ba6bed9f036e9899182117ef65f6874a87d7b528931ce3f6952`

```dockerfile
```

-	Layers:
	-	`sha256:cce8b5ac8c343b5203ae085c8bb266bc270e9dda025ab902403cc902b0332ded`  
		Last Modified: Tue, 24 Nov 2026 05:16:30 GMT  
		Size: 2.9 MB (2861839 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c9fc03d136054810f5fb5604f010ea6ad00cdcdaee4bbb9d195987f43c050eb`  
		Last Modified: Tue, 24 Nov 2026 05:16:30 GMT  
		Size: 15.9 KB (15856 bytes)  
		MIME: application/vnd.in-toto+json

### `chronograf:1.10.9` - linux; arm64 variant v8

```console
$ docker pull chronograf@sha256:7a1ffa727b0f6ccc4750e456143084c1a3426d3bd825953edc99772213907d3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.7 MB (81693398 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3161c24bc001fe514c108e9704ece0164a401334e830a989c3e1591c6377b10`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:43:42 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Tue, 24 Nov 2026 04:43:49 GMT
ENV CHRONOGRAF_VERSION=1.10.9
# Tue, 24 Nov 2026 04:43:49 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Tue, 24 Nov 2026 04:43:49 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Tue, 24 Nov 2026 04:43:49 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Tue, 24 Nov 2026 04:43:49 GMT
EXPOSE map[8888/tcp:{}]
# Tue, 24 Nov 2026 04:43:49 GMT
VOLUME [/var/lib/chronograf]
# Tue, 24 Nov 2026 04:43:49 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 04:43:49 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 04:43:49 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:612382e2fcd9a53dca72119213826c57c8ac0e15670f48f847d32a47fc12ac0e`  
		Last Modified: Tue, 24 Nov 2026 04:44:00 GMT  
		Size: 7.5 MB (7515242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:711fbf3e46a0055ec9aa1206925b7fb157c25781c2fef4a94a9a630315a4a4e5`  
		Last Modified: Tue, 24 Nov 2026 04:44:02 GMT  
		Size: 46.0 MB (46009386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d157684855a2ba6500248aad8d126dc21a7dacc11ed043cfc22081a045120752`  
		Last Modified: Tue, 24 Nov 2026 04:44:00 GMT  
		Size: 12.2 KB (12246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d359b215412904d00c28e30631f7762d315cc7ea0b5bdbebde338772c42c9fa2`  
		Last Modified: Tue, 24 Nov 2026 04:44:00 GMT  
		Size: 11.9 KB (11904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4486cfa3036fcd7087780e29d2488e1c5b019b09115d57175ed0140542e30781`  
		Last Modified: Tue, 24 Nov 2026 04:44:01 GMT  
		Size: 315.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.10.9` - unknown; unknown

```console
$ docker pull chronograf@sha256:117755ab309ab1157fb63b20d8c5a6cad62a694c1e619d5025b86d50dc298760
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2875684 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:96c479253d5e1fb869a92bf6465be21741e104a0ec070e4275b686a6ef0cf42b`

```dockerfile
```

-	Layers:
	-	`sha256:a636cf7a7bd7b1affbe55faaa6ae02eee77d06dead0bbc79173feb92841289ec`  
		Last Modified: Tue, 24 Nov 2026 04:44:00 GMT  
		Size: 2.9 MB (2859811 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4f40133a5ee2abb52f6b14e1cb4708ab293b401b79c66cbe97c6ee5ba1a23af6`  
		Last Modified: Tue, 24 Nov 2026 04:44:00 GMT  
		Size: 15.9 KB (15873 bytes)  
		MIME: application/vnd.in-toto+json

## `chronograf:1.10.9-alpine`

```console
$ docker pull chronograf@sha256:b4cd9a0e90f7b5af40fadb67b9c1b9d72522316456d6b58428ae3e3534fa9b40
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `chronograf:1.10.9-alpine` - linux; amd64

```console
$ docker pull chronograf@sha256:d73b93f7cef1f02ae244964898627538904fd6ae65ca94bb55f5997ea16e343a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.4 MB (36361089 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0ffb216d4bda8b42da0dfa48c243db50ccf424754ccfb9f8d0fff8c54a229f1`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:16:56 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Thu, 05 Nov 2026 19:16:57 GMT
RUN apk add --no-cache ca-certificates setpriv &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:17:03 GMT
ENV CHRONOGRAF_VERSION=1.10.9
# Thu, 05 Nov 2026 19:17:03 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/chronograf/releases/chronograf-${CHRONOGRAF_VERSION}-static_linux_amd64.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/chronograf/releases/chronograf-${CHRONOGRAF_VERSION}-static_linux_amd64.tar.gz &&     gpg --batch --verify chronograf-${CHRONOGRAF_VERSION}-static_linux_amd64.tar.gz.asc chronograf-${CHRONOGRAF_VERSION}-static_linux_amd64.tar.gz &&     mkdir -p /usr/src &&     tar -C /usr/src -xzf chronograf-${CHRONOGRAF_VERSION}-static_linux_amd64.tar.gz &&     rm -f /usr/src/chronograf-*/chronograf.conf &&     chmod +x /usr/src/chronograf-*/* &&     cp -a /usr/src/chronograf-*/* /usr/bin/ &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S chronograf &&     adduser -S chronograf -G chronograf &&     mkdir -m 0750 -p /var/lib/chronograf &&     chown chronograf:chronograf /var/lib/chronograf # buildkit
# Thu, 05 Nov 2026 19:17:03 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Thu, 05 Nov 2026 19:17:03 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Thu, 05 Nov 2026 19:17:03 GMT
EXPOSE map[8888/tcp:{}]
# Thu, 05 Nov 2026 19:17:03 GMT
VOLUME [/var/lib/chronograf]
# Thu, 05 Nov 2026 19:17:03 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:17:03 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 05 Nov 2026 19:17:03 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8d0b430127862f02e871c296054998ef40b26a469b15eaae2018b23d2f6d22d`  
		Last Modified: Thu, 05 Nov 2026 19:17:12 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e8526706d0ae0ec8d1772520d6d093c4b9cea9cba72cd63ee4d4e7f83292b86`  
		Last Modified: Thu, 05 Nov 2026 19:17:12 GMT  
		Size: 293.8 KB (293839 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e040aec9df10a353cd84090cd082c07aa2ab66ce42934e0c443eef25dce6705a`  
		Last Modified: Thu, 05 Nov 2026 19:17:13 GMT  
		Size: 32.2 MB (32188860 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3389750953ff8e626b7f36363878efecf575957dfaf9cd4b1cae9ab0666407b`  
		Last Modified: Thu, 05 Nov 2026 19:17:12 GMT  
		Size: 12.2 KB (12231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06c5a2cc4df0e2e04a74b498986e38001cf5ee8d9efe1116ed71ae559c1ffbce`  
		Last Modified: Thu, 05 Nov 2026 19:17:13 GMT  
		Size: 11.9 KB (11894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:326912d7e0da03ea6a5dfb9b4dd064fdc70c3bed680e5947e17be4149f775404`  
		Last Modified: Thu, 05 Nov 2026 19:17:13 GMT  
		Size: 313.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.10.9-alpine` - unknown; unknown

```console
$ docker pull chronograf@sha256:13d24eb02dff4f6c73c9599a678533f74f5d7fae1c0c1e6e27799b4b57a9f5ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.9 KB (251939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df16e5befe3dc11b81406754dedc3afff2f5d6223bb47447baf986ece658ba28`

```dockerfile
```

-	Layers:
	-	`sha256:914a46ae8fcfcb42e7a11b859b87637f427f618a6e0164b8fa82fc0adf8b6057`  
		Last Modified: Thu, 05 Nov 2026 19:17:12 GMT  
		Size: 234.4 KB (234433 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1f68adfe934afe58bd6ac08cb1efb15365726433d82eb8cc992e3b4064e93690`  
		Last Modified: Thu, 05 Nov 2026 19:17:12 GMT  
		Size: 17.5 KB (17506 bytes)  
		MIME: application/vnd.in-toto+json

## `chronograf:1.11`

```console
$ docker pull chronograf@sha256:4392c52304c40ea5256fb81a26292be0caee8d91439b93bcae935c03a18daa8a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `chronograf:1.11` - linux; amd64

```console
$ docker pull chronograf@sha256:d6616b0087e9dc6beed389fd83d2140bc33684145a4d81b93d2d0875911dd8aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **97.1 MB (97082756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3abc5d53abdee6398ab992ebe511a975c34d02111c8868746b567482ef97e8a`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 19:44:26 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Wed, 09 Dec 2026 19:44:32 GMT
ENV CHRONOGRAF_VERSION=1.11.9
# Wed, 09 Dec 2026 19:44:32 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Wed, 09 Dec 2026 19:44:32 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Wed, 09 Dec 2026 19:44:32 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Wed, 09 Dec 2026 19:44:32 GMT
EXPOSE map[8888/tcp:{}]
# Wed, 09 Dec 2026 19:44:32 GMT
VOLUME [/var/lib/chronograf]
# Wed, 09 Dec 2026 19:44:33 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 19:44:33 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 19:44:33 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b594760736f87d1f31c69a95a6e716cb55c7a964cb8cb5652b7840e08c33026`  
		Last Modified: Wed, 09 Dec 2026 19:44:47 GMT  
		Size: 7.7 MB (7704323 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0986a50c355cd744a5fc8bece0d6a9eb7c24ed27dd7dd0c0b3d816fbc84eff81`  
		Last Modified: Wed, 09 Dec 2026 19:44:48 GMT  
		Size: 61.1 MB (61106016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dff9fc5017d7cba554cd393353bf3075ac7f5eb4ef23b6862f53b70283217e8c`  
		Last Modified: Wed, 09 Dec 2026 19:44:46 GMT  
		Size: 12.2 KB (12241 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bb49f50f064de0a4e3ee97701da5d1e59c25722d3cb47cc3c6ecab86ec80343`  
		Last Modified: Wed, 09 Dec 2026 19:44:46 GMT  
		Size: 11.9 KB (11901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8fd7e69e79f8eed31047f278829681640dcc1360516e0e139c16c5841ca13e0`  
		Last Modified: Wed, 09 Dec 2026 19:44:47 GMT  
		Size: 315.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.11` - unknown; unknown

```console
$ docker pull chronograf@sha256:0fc9249d77db5def13944d901618e762b636afcbd545a905d2ef07a73e0fa792
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2894972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:531da62b234a9ee7e651fe5878dcc6073e80d6276c0410c502235b7c6b3de9e7`

```dockerfile
```

-	Layers:
	-	`sha256:8fc7a063afb19e32b28df68e0badbc2d6cbdf8109449c71d069be3e87b6d5cd3`  
		Last Modified: Wed, 09 Dec 2026 19:44:46 GMT  
		Size: 2.9 MB (2878887 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:af458c062a8808b167b5777c539cd9483eafc06298b7254ec1fd63e720c23b34`  
		Last Modified: Wed, 09 Dec 2026 19:44:46 GMT  
		Size: 16.1 KB (16085 bytes)  
		MIME: application/vnd.in-toto+json

### `chronograf:1.11` - linux; arm64 variant v8

```console
$ docker pull chronograf@sha256:b83946779a52cd450cac8d916afeab1fb9d27f5f1e46fc22ac993a936f85afc5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.7 MB (93721838 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62528c519911582f08181a57568854522187271b07d686498bc1ce59b1fe78e5`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 19:45:15 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Wed, 09 Dec 2026 19:45:22 GMT
ENV CHRONOGRAF_VERSION=1.11.9
# Wed, 09 Dec 2026 19:45:22 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Wed, 09 Dec 2026 19:45:22 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Wed, 09 Dec 2026 19:45:22 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Wed, 09 Dec 2026 19:45:22 GMT
EXPOSE map[8888/tcp:{}]
# Wed, 09 Dec 2026 19:45:22 GMT
VOLUME [/var/lib/chronograf]
# Wed, 09 Dec 2026 19:45:22 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 19:45:22 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 19:45:22 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3336747c10f5ddc7f3898b1a21320218110ac52db8663e449d21dd515ba300f6`  
		Last Modified: Wed, 09 Dec 2026 19:45:37 GMT  
		Size: 7.5 MB (7515194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8f262c7cdc7fbaad133a36bf51ebbe83e663b33edca9de2695dcf852ac80ebd`  
		Last Modified: Wed, 09 Dec 2026 19:45:38 GMT  
		Size: 58.0 MB (58037867 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c93f441c0aa3a4d2422dcd23bc1e8f250ef0f671dd3582f2233e9b34436adb3`  
		Last Modified: Wed, 09 Dec 2026 19:45:36 GMT  
		Size: 12.2 KB (12248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c13996b74cc5b96a13c35770c0a968bff04e93e0ac3301b8469a4b3dc8c6fa9`  
		Last Modified: Wed, 09 Dec 2026 19:45:36 GMT  
		Size: 11.9 KB (11908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d08e9442b1d0da9c49c9d82ef7a1f3af56508a77d4cbf1ee414ffac601f34238`  
		Last Modified: Wed, 09 Dec 2026 19:45:37 GMT  
		Size: 316.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.11` - unknown; unknown

```console
$ docker pull chronograf@sha256:9d572e7781ca291379b7aebfec5f4a05059dbc668ee67584ff606f7948e0c509
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2894293 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5124a0bf36f374519741744e48853687d2e8fbb64841a18dde1b9b2a2709a2e`

```dockerfile
```

-	Layers:
	-	`sha256:c6900b2c0c4c088f01b24cf42fe5f037a5a3882345e052e083de6d8ccf02fd20`  
		Last Modified: Wed, 09 Dec 2026 19:45:36 GMT  
		Size: 2.9 MB (2878101 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:077b60f1166c010740a694682522e525e133a90c4f502598f27843b9c2b1ab33`  
		Last Modified: Wed, 09 Dec 2026 19:45:36 GMT  
		Size: 16.2 KB (16192 bytes)  
		MIME: application/vnd.in-toto+json

## `chronograf:1.11-alpine`

```console
$ docker pull chronograf@sha256:7bca5973cdb6d7e274c15233fc04a3d48434007afd032be5afd674b075e16eaf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `chronograf:1.11-alpine` - linux; amd64

```console
$ docker pull chronograf@sha256:42596109347d483bf88700ee3ca35caba6a7935c78624182397eb745abb24512
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.3 MB (66305246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e8e22267e9f557ef767a201596b01a4c93fdd242ae2d86bf2512e9393eb924f`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 19:44:20 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Wed, 09 Dec 2026 19:44:21 GMT
RUN apk add --no-cache ca-certificates setpriv &&     update-ca-certificates # buildkit
# Wed, 09 Dec 2026 19:44:27 GMT
ENV CHRONOGRAF_VERSION=1.11.9
# Wed, 09 Dec 2026 19:44:27 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/chronograf/releases/chronograf-${CHRONOGRAF_VERSION}_linux_amd64.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/chronograf/releases/chronograf-${CHRONOGRAF_VERSION}_linux_amd64.tar.gz &&     gpg --batch --verify chronograf-${CHRONOGRAF_VERSION}_linux_amd64.tar.gz.asc chronograf-${CHRONOGRAF_VERSION}_linux_amd64.tar.gz &&     mkdir -p /usr/src &&     tar -C /usr/src -xzf chronograf-${CHRONOGRAF_VERSION}_linux_amd64.tar.gz &&     rm -f /usr/src/chronograf-*/chronograf.conf &&     chmod +x /usr/src/chronograf-*/usr/bin/* &&     cp -a /usr/src/chronograf-*/usr/bin/* /usr/bin &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S chronograf &&     adduser -S chronograf -G chronograf &&     mkdir -m 0750 -p /var/lib/chronograf &&     chown chronograf:chronograf /var/lib/chronograf # buildkit
# Wed, 09 Dec 2026 19:44:27 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Wed, 09 Dec 2026 19:44:27 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Wed, 09 Dec 2026 19:44:27 GMT
EXPOSE map[8888/tcp:{}]
# Wed, 09 Dec 2026 19:44:27 GMT
VOLUME [/var/lib/chronograf]
# Wed, 09 Dec 2026 19:44:27 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 19:44:27 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 19:44:27 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:173d91f44bbff001ac440672e232dfc44a6e8d08cf84dda2f17792072e4fa11e`  
		Last Modified: Wed, 09 Dec 2026 19:44:39 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5462b0041b54a4722d96f06cf2291d2b24f3137236a9b71c56b9818f30faed1`  
		Last Modified: Wed, 09 Dec 2026 19:44:40 GMT  
		Size: 293.9 KB (293856 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8d352653bb6b703e86e1ee49ccf5d845cd5bd1345248292942608d7e6e8e7fa`  
		Last Modified: Wed, 09 Dec 2026 19:44:41 GMT  
		Size: 62.1 MB (62132987 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:883342a45a19cc0f259c2f616cd67ede1d4c3339be57f79efe807df74efbfb94`  
		Last Modified: Wed, 09 Dec 2026 19:44:40 GMT  
		Size: 12.2 KB (12239 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bacb25c16811cd830fb8d0dd225884a7fd2528fc2b7fdce519b6d9558a74e388`  
		Last Modified: Wed, 09 Dec 2026 19:44:41 GMT  
		Size: 11.9 KB (11898 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c8a617a1d973d34ab50ee3525bde585f9b48003679419bf015f71f88c99dbf9`  
		Last Modified: Wed, 09 Dec 2026 19:44:41 GMT  
		Size: 314.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.11-alpine` - unknown; unknown

```console
$ docker pull chronograf@sha256:6876286d6cb33e28659db8da30dc0f3830bec4085b933f3d68a528c39d9d91b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **271.5 KB (271534 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c4779ebf37fb19dee0138adc044fe5937eb43cde68c2e377378c7d4ff21eca7`

```dockerfile
```

-	Layers:
	-	`sha256:cb666dc609adb56e8837c9503d0192aecdf59b5217490e63013ca3262d4304a7`  
		Last Modified: Wed, 09 Dec 2026 19:44:40 GMT  
		Size: 253.8 KB (253770 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d7cf0b4f5d750f191a8493f2607f0c1d87e7acaaf49d7a925560d28029fbd924`  
		Last Modified: Wed, 09 Dec 2026 19:44:39 GMT  
		Size: 17.8 KB (17764 bytes)  
		MIME: application/vnd.in-toto+json

## `chronograf:1.11.9`

```console
$ docker pull chronograf@sha256:4392c52304c40ea5256fb81a26292be0caee8d91439b93bcae935c03a18daa8a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `chronograf:1.11.9` - linux; amd64

```console
$ docker pull chronograf@sha256:d6616b0087e9dc6beed389fd83d2140bc33684145a4d81b93d2d0875911dd8aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **97.1 MB (97082756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3abc5d53abdee6398ab992ebe511a975c34d02111c8868746b567482ef97e8a`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 19:44:26 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Wed, 09 Dec 2026 19:44:32 GMT
ENV CHRONOGRAF_VERSION=1.11.9
# Wed, 09 Dec 2026 19:44:32 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Wed, 09 Dec 2026 19:44:32 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Wed, 09 Dec 2026 19:44:32 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Wed, 09 Dec 2026 19:44:32 GMT
EXPOSE map[8888/tcp:{}]
# Wed, 09 Dec 2026 19:44:32 GMT
VOLUME [/var/lib/chronograf]
# Wed, 09 Dec 2026 19:44:33 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 19:44:33 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 19:44:33 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b594760736f87d1f31c69a95a6e716cb55c7a964cb8cb5652b7840e08c33026`  
		Last Modified: Wed, 09 Dec 2026 19:44:47 GMT  
		Size: 7.7 MB (7704323 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0986a50c355cd744a5fc8bece0d6a9eb7c24ed27dd7dd0c0b3d816fbc84eff81`  
		Last Modified: Wed, 09 Dec 2026 19:44:48 GMT  
		Size: 61.1 MB (61106016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dff9fc5017d7cba554cd393353bf3075ac7f5eb4ef23b6862f53b70283217e8c`  
		Last Modified: Wed, 09 Dec 2026 19:44:46 GMT  
		Size: 12.2 KB (12241 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bb49f50f064de0a4e3ee97701da5d1e59c25722d3cb47cc3c6ecab86ec80343`  
		Last Modified: Wed, 09 Dec 2026 19:44:46 GMT  
		Size: 11.9 KB (11901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8fd7e69e79f8eed31047f278829681640dcc1360516e0e139c16c5841ca13e0`  
		Last Modified: Wed, 09 Dec 2026 19:44:47 GMT  
		Size: 315.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.11.9` - unknown; unknown

```console
$ docker pull chronograf@sha256:0fc9249d77db5def13944d901618e762b636afcbd545a905d2ef07a73e0fa792
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2894972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:531da62b234a9ee7e651fe5878dcc6073e80d6276c0410c502235b7c6b3de9e7`

```dockerfile
```

-	Layers:
	-	`sha256:8fc7a063afb19e32b28df68e0badbc2d6cbdf8109449c71d069be3e87b6d5cd3`  
		Last Modified: Wed, 09 Dec 2026 19:44:46 GMT  
		Size: 2.9 MB (2878887 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:af458c062a8808b167b5777c539cd9483eafc06298b7254ec1fd63e720c23b34`  
		Last Modified: Wed, 09 Dec 2026 19:44:46 GMT  
		Size: 16.1 KB (16085 bytes)  
		MIME: application/vnd.in-toto+json

### `chronograf:1.11.9` - linux; arm64 variant v8

```console
$ docker pull chronograf@sha256:b83946779a52cd450cac8d916afeab1fb9d27f5f1e46fc22ac993a936f85afc5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.7 MB (93721838 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62528c519911582f08181a57568854522187271b07d686498bc1ce59b1fe78e5`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 19:45:15 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Wed, 09 Dec 2026 19:45:22 GMT
ENV CHRONOGRAF_VERSION=1.11.9
# Wed, 09 Dec 2026 19:45:22 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Wed, 09 Dec 2026 19:45:22 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Wed, 09 Dec 2026 19:45:22 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Wed, 09 Dec 2026 19:45:22 GMT
EXPOSE map[8888/tcp:{}]
# Wed, 09 Dec 2026 19:45:22 GMT
VOLUME [/var/lib/chronograf]
# Wed, 09 Dec 2026 19:45:22 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 19:45:22 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 19:45:22 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3336747c10f5ddc7f3898b1a21320218110ac52db8663e449d21dd515ba300f6`  
		Last Modified: Wed, 09 Dec 2026 19:45:37 GMT  
		Size: 7.5 MB (7515194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8f262c7cdc7fbaad133a36bf51ebbe83e663b33edca9de2695dcf852ac80ebd`  
		Last Modified: Wed, 09 Dec 2026 19:45:38 GMT  
		Size: 58.0 MB (58037867 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c93f441c0aa3a4d2422dcd23bc1e8f250ef0f671dd3582f2233e9b34436adb3`  
		Last Modified: Wed, 09 Dec 2026 19:45:36 GMT  
		Size: 12.2 KB (12248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c13996b74cc5b96a13c35770c0a968bff04e93e0ac3301b8469a4b3dc8c6fa9`  
		Last Modified: Wed, 09 Dec 2026 19:45:36 GMT  
		Size: 11.9 KB (11908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d08e9442b1d0da9c49c9d82ef7a1f3af56508a77d4cbf1ee414ffac601f34238`  
		Last Modified: Wed, 09 Dec 2026 19:45:37 GMT  
		Size: 316.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.11.9` - unknown; unknown

```console
$ docker pull chronograf@sha256:9d572e7781ca291379b7aebfec5f4a05059dbc668ee67584ff606f7948e0c509
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2894293 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5124a0bf36f374519741744e48853687d2e8fbb64841a18dde1b9b2a2709a2e`

```dockerfile
```

-	Layers:
	-	`sha256:c6900b2c0c4c088f01b24cf42fe5f037a5a3882345e052e083de6d8ccf02fd20`  
		Last Modified: Wed, 09 Dec 2026 19:45:36 GMT  
		Size: 2.9 MB (2878101 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:077b60f1166c010740a694682522e525e133a90c4f502598f27843b9c2b1ab33`  
		Last Modified: Wed, 09 Dec 2026 19:45:36 GMT  
		Size: 16.2 KB (16192 bytes)  
		MIME: application/vnd.in-toto+json

## `chronograf:1.11.9-alpine`

```console
$ docker pull chronograf@sha256:7bca5973cdb6d7e274c15233fc04a3d48434007afd032be5afd674b075e16eaf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `chronograf:1.11.9-alpine` - linux; amd64

```console
$ docker pull chronograf@sha256:42596109347d483bf88700ee3ca35caba6a7935c78624182397eb745abb24512
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.3 MB (66305246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e8e22267e9f557ef767a201596b01a4c93fdd242ae2d86bf2512e9393eb924f`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 19:44:20 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Wed, 09 Dec 2026 19:44:21 GMT
RUN apk add --no-cache ca-certificates setpriv &&     update-ca-certificates # buildkit
# Wed, 09 Dec 2026 19:44:27 GMT
ENV CHRONOGRAF_VERSION=1.11.9
# Wed, 09 Dec 2026 19:44:27 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/chronograf/releases/chronograf-${CHRONOGRAF_VERSION}_linux_amd64.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/chronograf/releases/chronograf-${CHRONOGRAF_VERSION}_linux_amd64.tar.gz &&     gpg --batch --verify chronograf-${CHRONOGRAF_VERSION}_linux_amd64.tar.gz.asc chronograf-${CHRONOGRAF_VERSION}_linux_amd64.tar.gz &&     mkdir -p /usr/src &&     tar -C /usr/src -xzf chronograf-${CHRONOGRAF_VERSION}_linux_amd64.tar.gz &&     rm -f /usr/src/chronograf-*/chronograf.conf &&     chmod +x /usr/src/chronograf-*/usr/bin/* &&     cp -a /usr/src/chronograf-*/usr/bin/* /usr/bin &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S chronograf &&     adduser -S chronograf -G chronograf &&     mkdir -m 0750 -p /var/lib/chronograf &&     chown chronograf:chronograf /var/lib/chronograf # buildkit
# Wed, 09 Dec 2026 19:44:27 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Wed, 09 Dec 2026 19:44:27 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Wed, 09 Dec 2026 19:44:27 GMT
EXPOSE map[8888/tcp:{}]
# Wed, 09 Dec 2026 19:44:27 GMT
VOLUME [/var/lib/chronograf]
# Wed, 09 Dec 2026 19:44:27 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 19:44:27 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 19:44:27 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:173d91f44bbff001ac440672e232dfc44a6e8d08cf84dda2f17792072e4fa11e`  
		Last Modified: Wed, 09 Dec 2026 19:44:39 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5462b0041b54a4722d96f06cf2291d2b24f3137236a9b71c56b9818f30faed1`  
		Last Modified: Wed, 09 Dec 2026 19:44:40 GMT  
		Size: 293.9 KB (293856 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8d352653bb6b703e86e1ee49ccf5d845cd5bd1345248292942608d7e6e8e7fa`  
		Last Modified: Wed, 09 Dec 2026 19:44:41 GMT  
		Size: 62.1 MB (62132987 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:883342a45a19cc0f259c2f616cd67ede1d4c3339be57f79efe807df74efbfb94`  
		Last Modified: Wed, 09 Dec 2026 19:44:40 GMT  
		Size: 12.2 KB (12239 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bacb25c16811cd830fb8d0dd225884a7fd2528fc2b7fdce519b6d9558a74e388`  
		Last Modified: Wed, 09 Dec 2026 19:44:41 GMT  
		Size: 11.9 KB (11898 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c8a617a1d973d34ab50ee3525bde585f9b48003679419bf015f71f88c99dbf9`  
		Last Modified: Wed, 09 Dec 2026 19:44:41 GMT  
		Size: 314.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.11.9-alpine` - unknown; unknown

```console
$ docker pull chronograf@sha256:6876286d6cb33e28659db8da30dc0f3830bec4085b933f3d68a528c39d9d91b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **271.5 KB (271534 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c4779ebf37fb19dee0138adc044fe5937eb43cde68c2e377378c7d4ff21eca7`

```dockerfile
```

-	Layers:
	-	`sha256:cb666dc609adb56e8837c9503d0192aecdf59b5217490e63013ca3262d4304a7`  
		Last Modified: Wed, 09 Dec 2026 19:44:40 GMT  
		Size: 253.8 KB (253770 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d7cf0b4f5d750f191a8493f2607f0c1d87e7acaaf49d7a925560d28029fbd924`  
		Last Modified: Wed, 09 Dec 2026 19:44:39 GMT  
		Size: 17.8 KB (17764 bytes)  
		MIME: application/vnd.in-toto+json

## `chronograf:alpine`

```console
$ docker pull chronograf@sha256:7bca5973cdb6d7e274c15233fc04a3d48434007afd032be5afd674b075e16eaf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `chronograf:alpine` - linux; amd64

```console
$ docker pull chronograf@sha256:42596109347d483bf88700ee3ca35caba6a7935c78624182397eb745abb24512
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.3 MB (66305246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e8e22267e9f557ef767a201596b01a4c93fdd242ae2d86bf2512e9393eb924f`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 19:44:20 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Wed, 09 Dec 2026 19:44:21 GMT
RUN apk add --no-cache ca-certificates setpriv &&     update-ca-certificates # buildkit
# Wed, 09 Dec 2026 19:44:27 GMT
ENV CHRONOGRAF_VERSION=1.11.9
# Wed, 09 Dec 2026 19:44:27 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/chronograf/releases/chronograf-${CHRONOGRAF_VERSION}_linux_amd64.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/chronograf/releases/chronograf-${CHRONOGRAF_VERSION}_linux_amd64.tar.gz &&     gpg --batch --verify chronograf-${CHRONOGRAF_VERSION}_linux_amd64.tar.gz.asc chronograf-${CHRONOGRAF_VERSION}_linux_amd64.tar.gz &&     mkdir -p /usr/src &&     tar -C /usr/src -xzf chronograf-${CHRONOGRAF_VERSION}_linux_amd64.tar.gz &&     rm -f /usr/src/chronograf-*/chronograf.conf &&     chmod +x /usr/src/chronograf-*/usr/bin/* &&     cp -a /usr/src/chronograf-*/usr/bin/* /usr/bin &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S chronograf &&     adduser -S chronograf -G chronograf &&     mkdir -m 0750 -p /var/lib/chronograf &&     chown chronograf:chronograf /var/lib/chronograf # buildkit
# Wed, 09 Dec 2026 19:44:27 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Wed, 09 Dec 2026 19:44:27 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Wed, 09 Dec 2026 19:44:27 GMT
EXPOSE map[8888/tcp:{}]
# Wed, 09 Dec 2026 19:44:27 GMT
VOLUME [/var/lib/chronograf]
# Wed, 09 Dec 2026 19:44:27 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 19:44:27 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 19:44:27 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:173d91f44bbff001ac440672e232dfc44a6e8d08cf84dda2f17792072e4fa11e`  
		Last Modified: Wed, 09 Dec 2026 19:44:39 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5462b0041b54a4722d96f06cf2291d2b24f3137236a9b71c56b9818f30faed1`  
		Last Modified: Wed, 09 Dec 2026 19:44:40 GMT  
		Size: 293.9 KB (293856 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8d352653bb6b703e86e1ee49ccf5d845cd5bd1345248292942608d7e6e8e7fa`  
		Last Modified: Wed, 09 Dec 2026 19:44:41 GMT  
		Size: 62.1 MB (62132987 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:883342a45a19cc0f259c2f616cd67ede1d4c3339be57f79efe807df74efbfb94`  
		Last Modified: Wed, 09 Dec 2026 19:44:40 GMT  
		Size: 12.2 KB (12239 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bacb25c16811cd830fb8d0dd225884a7fd2528fc2b7fdce519b6d9558a74e388`  
		Last Modified: Wed, 09 Dec 2026 19:44:41 GMT  
		Size: 11.9 KB (11898 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c8a617a1d973d34ab50ee3525bde585f9b48003679419bf015f71f88c99dbf9`  
		Last Modified: Wed, 09 Dec 2026 19:44:41 GMT  
		Size: 314.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:alpine` - unknown; unknown

```console
$ docker pull chronograf@sha256:6876286d6cb33e28659db8da30dc0f3830bec4085b933f3d68a528c39d9d91b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **271.5 KB (271534 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c4779ebf37fb19dee0138adc044fe5937eb43cde68c2e377378c7d4ff21eca7`

```dockerfile
```

-	Layers:
	-	`sha256:cb666dc609adb56e8837c9503d0192aecdf59b5217490e63013ca3262d4304a7`  
		Last Modified: Wed, 09 Dec 2026 19:44:40 GMT  
		Size: 253.8 KB (253770 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d7cf0b4f5d750f191a8493f2607f0c1d87e7acaaf49d7a925560d28029fbd924`  
		Last Modified: Wed, 09 Dec 2026 19:44:39 GMT  
		Size: 17.8 KB (17764 bytes)  
		MIME: application/vnd.in-toto+json

## `chronograf:latest`

```console
$ docker pull chronograf@sha256:4392c52304c40ea5256fb81a26292be0caee8d91439b93bcae935c03a18daa8a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `chronograf:latest` - linux; amd64

```console
$ docker pull chronograf@sha256:d6616b0087e9dc6beed389fd83d2140bc33684145a4d81b93d2d0875911dd8aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **97.1 MB (97082756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3abc5d53abdee6398ab992ebe511a975c34d02111c8868746b567482ef97e8a`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 19:44:26 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Wed, 09 Dec 2026 19:44:32 GMT
ENV CHRONOGRAF_VERSION=1.11.9
# Wed, 09 Dec 2026 19:44:32 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Wed, 09 Dec 2026 19:44:32 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Wed, 09 Dec 2026 19:44:32 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Wed, 09 Dec 2026 19:44:32 GMT
EXPOSE map[8888/tcp:{}]
# Wed, 09 Dec 2026 19:44:32 GMT
VOLUME [/var/lib/chronograf]
# Wed, 09 Dec 2026 19:44:33 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 19:44:33 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 19:44:33 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b594760736f87d1f31c69a95a6e716cb55c7a964cb8cb5652b7840e08c33026`  
		Last Modified: Wed, 09 Dec 2026 19:44:47 GMT  
		Size: 7.7 MB (7704323 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0986a50c355cd744a5fc8bece0d6a9eb7c24ed27dd7dd0c0b3d816fbc84eff81`  
		Last Modified: Wed, 09 Dec 2026 19:44:48 GMT  
		Size: 61.1 MB (61106016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dff9fc5017d7cba554cd393353bf3075ac7f5eb4ef23b6862f53b70283217e8c`  
		Last Modified: Wed, 09 Dec 2026 19:44:46 GMT  
		Size: 12.2 KB (12241 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bb49f50f064de0a4e3ee97701da5d1e59c25722d3cb47cc3c6ecab86ec80343`  
		Last Modified: Wed, 09 Dec 2026 19:44:46 GMT  
		Size: 11.9 KB (11901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8fd7e69e79f8eed31047f278829681640dcc1360516e0e139c16c5841ca13e0`  
		Last Modified: Wed, 09 Dec 2026 19:44:47 GMT  
		Size: 315.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:latest` - unknown; unknown

```console
$ docker pull chronograf@sha256:0fc9249d77db5def13944d901618e762b636afcbd545a905d2ef07a73e0fa792
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2894972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:531da62b234a9ee7e651fe5878dcc6073e80d6276c0410c502235b7c6b3de9e7`

```dockerfile
```

-	Layers:
	-	`sha256:8fc7a063afb19e32b28df68e0badbc2d6cbdf8109449c71d069be3e87b6d5cd3`  
		Last Modified: Wed, 09 Dec 2026 19:44:46 GMT  
		Size: 2.9 MB (2878887 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:af458c062a8808b167b5777c539cd9483eafc06298b7254ec1fd63e720c23b34`  
		Last Modified: Wed, 09 Dec 2026 19:44:46 GMT  
		Size: 16.1 KB (16085 bytes)  
		MIME: application/vnd.in-toto+json

### `chronograf:latest` - linux; arm64 variant v8

```console
$ docker pull chronograf@sha256:b83946779a52cd450cac8d916afeab1fb9d27f5f1e46fc22ac993a936f85afc5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.7 MB (93721838 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62528c519911582f08181a57568854522187271b07d686498bc1ce59b1fe78e5`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 19:45:15 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Wed, 09 Dec 2026 19:45:22 GMT
ENV CHRONOGRAF_VERSION=1.11.9
# Wed, 09 Dec 2026 19:45:22 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Wed, 09 Dec 2026 19:45:22 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Wed, 09 Dec 2026 19:45:22 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Wed, 09 Dec 2026 19:45:22 GMT
EXPOSE map[8888/tcp:{}]
# Wed, 09 Dec 2026 19:45:22 GMT
VOLUME [/var/lib/chronograf]
# Wed, 09 Dec 2026 19:45:22 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 09 Dec 2026 19:45:22 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 09 Dec 2026 19:45:22 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3336747c10f5ddc7f3898b1a21320218110ac52db8663e449d21dd515ba300f6`  
		Last Modified: Wed, 09 Dec 2026 19:45:37 GMT  
		Size: 7.5 MB (7515194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8f262c7cdc7fbaad133a36bf51ebbe83e663b33edca9de2695dcf852ac80ebd`  
		Last Modified: Wed, 09 Dec 2026 19:45:38 GMT  
		Size: 58.0 MB (58037867 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c93f441c0aa3a4d2422dcd23bc1e8f250ef0f671dd3582f2233e9b34436adb3`  
		Last Modified: Wed, 09 Dec 2026 19:45:36 GMT  
		Size: 12.2 KB (12248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c13996b74cc5b96a13c35770c0a968bff04e93e0ac3301b8469a4b3dc8c6fa9`  
		Last Modified: Wed, 09 Dec 2026 19:45:36 GMT  
		Size: 11.9 KB (11908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d08e9442b1d0da9c49c9d82ef7a1f3af56508a77d4cbf1ee414ffac601f34238`  
		Last Modified: Wed, 09 Dec 2026 19:45:37 GMT  
		Size: 316.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:latest` - unknown; unknown

```console
$ docker pull chronograf@sha256:9d572e7781ca291379b7aebfec5f4a05059dbc668ee67584ff606f7948e0c509
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2894293 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5124a0bf36f374519741744e48853687d2e8fbb64841a18dde1b9b2a2709a2e`

```dockerfile
```

-	Layers:
	-	`sha256:c6900b2c0c4c088f01b24cf42fe5f037a5a3882345e052e083de6d8ccf02fd20`  
		Last Modified: Wed, 09 Dec 2026 19:45:36 GMT  
		Size: 2.9 MB (2878101 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:077b60f1166c010740a694682522e525e133a90c4f502598f27843b9c2b1ab33`  
		Last Modified: Wed, 09 Dec 2026 19:45:36 GMT  
		Size: 16.2 KB (16192 bytes)  
		MIME: application/vnd.in-toto+json
