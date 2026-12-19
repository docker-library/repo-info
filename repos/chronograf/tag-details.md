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
$ docker pull chronograf@sha256:b6ce10a41b6eca7e2148e64680b715b326b1b4635e0f79b5ee4f39ca24bc8f21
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
$ docker pull chronograf@sha256:bfd601e3ea0e2c78e5848206c617a1f0270867849739642af9d4c1228afc5832
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **84.9 MB (84850600 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c9f006d0363ed0f21cf2b53dfd3d5e892ca8496e5539131262ce1712cdc048d`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:55 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 02:41:01 GMT
ENV CHRONOGRAF_VERSION=1.10.9
# Sat, 19 Dec 2026 02:41:01 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:41:01 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Sat, 19 Dec 2026 02:41:01 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Sat, 19 Dec 2026 02:41:01 GMT
EXPOSE map[8888/tcp:{}]
# Sat, 19 Dec 2026 02:41:01 GMT
VOLUME [/var/lib/chronograf]
# Sat, 19 Dec 2026 02:41:01 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:41:01 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:41:01 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b4410950f2c2805b02fa0dedf692493214b6573dd4dc86bdcfc4391df242d2f`  
		Last Modified: Sat, 19 Dec 2026 02:41:11 GMT  
		Size: 7.7 MB (7704335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d08322484ad67d52fb052463b606478cedd70a53963a21acacf1399b7d00deaa`  
		Last Modified: Sat, 19 Dec 2026 02:41:13 GMT  
		Size: 48.9 MB (48868015 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:203344104805c98ed200d0215df5e74573c27d54c4b06e12431b0117c89a2f56`  
		Last Modified: Sat, 19 Dec 2026 02:41:11 GMT  
		Size: 12.2 KB (12246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11f5cafa73ebb06e2447a5b5816e7855ac9f8432271e5b50ee629efe0f3ac8fc`  
		Last Modified: Sat, 19 Dec 2026 02:41:11 GMT  
		Size: 11.9 KB (11905 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d0ed97844fee817df4db7d4564e79d2a46f63a4b0db8098d63bea76543bd224`  
		Last Modified: Sat, 19 Dec 2026 02:41:12 GMT  
		Size: 316.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.10` - unknown; unknown

```console
$ docker pull chronograf@sha256:b052f3b992cb86a0a2bf9d8e1ec282ffcc0bf1abf362405a3126dbde2e945515
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3068427 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e799eee843b144664212802147f32c1aaa22fc2f7d62b467146f79e0abcccc4b`

```dockerfile
```

-	Layers:
	-	`sha256:f4daf3848e4ba45773a30cc8fb6a71728d41ebe1b06c09fe89b1d6dab3806ad1`  
		Last Modified: Sat, 19 Dec 2026 02:41:11 GMT  
		Size: 3.1 MB (3052649 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:126039e3d6ed0cec7a7f6439c7d0f4f8eebca981a77063c27d1192781030db3a`  
		Last Modified: Sat, 19 Dec 2026 02:41:11 GMT  
		Size: 15.8 KB (15778 bytes)  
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
$ docker pull chronograf@sha256:b09deddd4f9b79d5035ab0c8b885a86282f5436c3a47d6162b08fdecf607fc5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.7 MB (81703161 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e2b11bf0651647bd9a52d670bd34940b077212d5359dd7b49c68a2edf1205226`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:45:06 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 02:45:12 GMT
ENV CHRONOGRAF_VERSION=1.10.9
# Sat, 19 Dec 2026 02:45:12 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:45:12 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Sat, 19 Dec 2026 02:45:12 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Sat, 19 Dec 2026 02:45:12 GMT
EXPOSE map[8888/tcp:{}]
# Sat, 19 Dec 2026 02:45:12 GMT
VOLUME [/var/lib/chronograf]
# Sat, 19 Dec 2026 02:45:12 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:45:12 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:45:12 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50f658ae7fb1315c4c114083a4f8062de427092853ab209da0593b7e2bdf8aef`  
		Last Modified: Sat, 19 Dec 2026 02:45:22 GMT  
		Size: 7.5 MB (7515201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f7a0853eb430131e9d890ea88ea2ba83e1504470781cb684bb309f2f2f1991d`  
		Last Modified: Sat, 19 Dec 2026 02:45:23 GMT  
		Size: 46.0 MB (46009374 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab97ba47846fd0291a300aedfa75b91e0df974f3e30ae140321797da210d0c4d`  
		Last Modified: Sat, 19 Dec 2026 02:45:22 GMT  
		Size: 12.2 KB (12249 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0a5ac42fb07b78a7c4fa7d3955e103f88f531ecdc124207dec091b038a22015`  
		Last Modified: Sat, 19 Dec 2026 02:45:22 GMT  
		Size: 11.9 KB (11906 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:625b93590f948244001af8431ca4b59ad0cc138f620a7a949d0a2234e59d17ed`  
		Last Modified: Sat, 19 Dec 2026 02:45:23 GMT  
		Size: 316.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.10` - unknown; unknown

```console
$ docker pull chronograf@sha256:b22b2bb641fd613ae24196732c4f68678fdccb45fef8f15c34c35413f896d89f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3068784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:326f345517033d8dab2951f86d008c0b50785a019ed5fb7f78c9eb952e83e89a`

```dockerfile
```

-	Layers:
	-	`sha256:b68bcafef08dd240cbea5aac1d149d86cff073923d719451ee5e6629f6a81c56`  
		Last Modified: Sat, 19 Dec 2026 02:45:22 GMT  
		Size: 3.1 MB (3052910 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c049fda8039fb9a3e59d8097810ba0b9bba4ca7c2279b644d44788460b29ab3d`  
		Last Modified: Sat, 19 Dec 2026 02:45:22 GMT  
		Size: 15.9 KB (15874 bytes)  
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
$ docker pull chronograf@sha256:b6ce10a41b6eca7e2148e64680b715b326b1b4635e0f79b5ee4f39ca24bc8f21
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
$ docker pull chronograf@sha256:bfd601e3ea0e2c78e5848206c617a1f0270867849739642af9d4c1228afc5832
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **84.9 MB (84850600 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c9f006d0363ed0f21cf2b53dfd3d5e892ca8496e5539131262ce1712cdc048d`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:55 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 02:41:01 GMT
ENV CHRONOGRAF_VERSION=1.10.9
# Sat, 19 Dec 2026 02:41:01 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:41:01 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Sat, 19 Dec 2026 02:41:01 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Sat, 19 Dec 2026 02:41:01 GMT
EXPOSE map[8888/tcp:{}]
# Sat, 19 Dec 2026 02:41:01 GMT
VOLUME [/var/lib/chronograf]
# Sat, 19 Dec 2026 02:41:01 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:41:01 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:41:01 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b4410950f2c2805b02fa0dedf692493214b6573dd4dc86bdcfc4391df242d2f`  
		Last Modified: Sat, 19 Dec 2026 02:41:11 GMT  
		Size: 7.7 MB (7704335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d08322484ad67d52fb052463b606478cedd70a53963a21acacf1399b7d00deaa`  
		Last Modified: Sat, 19 Dec 2026 02:41:13 GMT  
		Size: 48.9 MB (48868015 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:203344104805c98ed200d0215df5e74573c27d54c4b06e12431b0117c89a2f56`  
		Last Modified: Sat, 19 Dec 2026 02:41:11 GMT  
		Size: 12.2 KB (12246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11f5cafa73ebb06e2447a5b5816e7855ac9f8432271e5b50ee629efe0f3ac8fc`  
		Last Modified: Sat, 19 Dec 2026 02:41:11 GMT  
		Size: 11.9 KB (11905 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d0ed97844fee817df4db7d4564e79d2a46f63a4b0db8098d63bea76543bd224`  
		Last Modified: Sat, 19 Dec 2026 02:41:12 GMT  
		Size: 316.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.10.9` - unknown; unknown

```console
$ docker pull chronograf@sha256:b052f3b992cb86a0a2bf9d8e1ec282ffcc0bf1abf362405a3126dbde2e945515
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3068427 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e799eee843b144664212802147f32c1aaa22fc2f7d62b467146f79e0abcccc4b`

```dockerfile
```

-	Layers:
	-	`sha256:f4daf3848e4ba45773a30cc8fb6a71728d41ebe1b06c09fe89b1d6dab3806ad1`  
		Last Modified: Sat, 19 Dec 2026 02:41:11 GMT  
		Size: 3.1 MB (3052649 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:126039e3d6ed0cec7a7f6439c7d0f4f8eebca981a77063c27d1192781030db3a`  
		Last Modified: Sat, 19 Dec 2026 02:41:11 GMT  
		Size: 15.8 KB (15778 bytes)  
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
$ docker pull chronograf@sha256:b09deddd4f9b79d5035ab0c8b885a86282f5436c3a47d6162b08fdecf607fc5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.7 MB (81703161 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e2b11bf0651647bd9a52d670bd34940b077212d5359dd7b49c68a2edf1205226`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:45:06 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 02:45:12 GMT
ENV CHRONOGRAF_VERSION=1.10.9
# Sat, 19 Dec 2026 02:45:12 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:45:12 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Sat, 19 Dec 2026 02:45:12 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Sat, 19 Dec 2026 02:45:12 GMT
EXPOSE map[8888/tcp:{}]
# Sat, 19 Dec 2026 02:45:12 GMT
VOLUME [/var/lib/chronograf]
# Sat, 19 Dec 2026 02:45:12 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:45:12 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:45:12 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50f658ae7fb1315c4c114083a4f8062de427092853ab209da0593b7e2bdf8aef`  
		Last Modified: Sat, 19 Dec 2026 02:45:22 GMT  
		Size: 7.5 MB (7515201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f7a0853eb430131e9d890ea88ea2ba83e1504470781cb684bb309f2f2f1991d`  
		Last Modified: Sat, 19 Dec 2026 02:45:23 GMT  
		Size: 46.0 MB (46009374 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab97ba47846fd0291a300aedfa75b91e0df974f3e30ae140321797da210d0c4d`  
		Last Modified: Sat, 19 Dec 2026 02:45:22 GMT  
		Size: 12.2 KB (12249 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0a5ac42fb07b78a7c4fa7d3955e103f88f531ecdc124207dec091b038a22015`  
		Last Modified: Sat, 19 Dec 2026 02:45:22 GMT  
		Size: 11.9 KB (11906 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:625b93590f948244001af8431ca4b59ad0cc138f620a7a949d0a2234e59d17ed`  
		Last Modified: Sat, 19 Dec 2026 02:45:23 GMT  
		Size: 316.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.10.9` - unknown; unknown

```console
$ docker pull chronograf@sha256:b22b2bb641fd613ae24196732c4f68678fdccb45fef8f15c34c35413f896d89f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3068784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:326f345517033d8dab2951f86d008c0b50785a019ed5fb7f78c9eb952e83e89a`

```dockerfile
```

-	Layers:
	-	`sha256:b68bcafef08dd240cbea5aac1d149d86cff073923d719451ee5e6629f6a81c56`  
		Last Modified: Sat, 19 Dec 2026 02:45:22 GMT  
		Size: 3.1 MB (3052910 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c049fda8039fb9a3e59d8097810ba0b9bba4ca7c2279b644d44788460b29ab3d`  
		Last Modified: Sat, 19 Dec 2026 02:45:22 GMT  
		Size: 15.9 KB (15874 bytes)  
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
$ docker pull chronograf@sha256:4e7605fd446db1e3a3735dd204b45bc3f6a898de58478b1c80cbdbb5a83925c1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `chronograf:1.11` - linux; amd64

```console
$ docker pull chronograf@sha256:62c799c9708fcbc8c99c21dbbd75c115e297cfd0921ee0441f844232ee4752e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **97.1 MB (97088517 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85872dd20647dd32bda840430abedf8c9c1b618fbe1120b146f250562127bd7b`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:57 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 02:41:04 GMT
ENV CHRONOGRAF_VERSION=1.11.9
# Sat, 19 Dec 2026 02:41:04 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:41:04 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Sat, 19 Dec 2026 02:41:04 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Sat, 19 Dec 2026 02:41:04 GMT
EXPOSE map[8888/tcp:{}]
# Sat, 19 Dec 2026 02:41:04 GMT
VOLUME [/var/lib/chronograf]
# Sat, 19 Dec 2026 02:41:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:41:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:41:04 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f64722ce29cd35687e16cd3f10f75def8acbe158b4bbd0b23cf41c1cf283a88`  
		Last Modified: Sat, 19 Dec 2026 02:41:17 GMT  
		Size: 7.7 MB (7704268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b92ab664af920940cfdb20a46c9cdfac5833fd61e727129a00d7b3ac20d1eed7`  
		Last Modified: Sat, 19 Dec 2026 02:41:19 GMT  
		Size: 61.1 MB (61105994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03c3785285a3cbb4d65a0a434a4555be6b49ad1d26290273cc3bccf293d327be`  
		Last Modified: Sat, 19 Dec 2026 02:41:16 GMT  
		Size: 12.2 KB (12248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d437f10eb057685df8fd8f3d20ee30e6b4ecc81e53a544cdbc894d2e90653f6f`  
		Last Modified: Sat, 19 Dec 2026 02:41:16 GMT  
		Size: 11.9 KB (11908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dccae13c248f02a9848492ef359777ed06c619599fa379bb2246fff5faf49d1e`  
		Last Modified: Sat, 19 Dec 2026 02:41:17 GMT  
		Size: 316.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.11` - unknown; unknown

```console
$ docker pull chronograf@sha256:af0a650843ec627f7daa1a390313e50ff8fc5851f1e4033c34fc49ede5db548b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3159096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b7dbaa547ab5a908d475a685bbc93b310152b20cae9451ac1bb0228bc8e7892`

```dockerfile
```

-	Layers:
	-	`sha256:ff05f9c9a425443677b8ac7a1649dbd30a21a8f6ee515f03a5ecf1d214de3881`  
		Last Modified: Sat, 19 Dec 2026 02:41:17 GMT  
		Size: 3.1 MB (3143011 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d642b8385a0fe63b14b1e9a7aa2fd3a91c42bce3d43acb6f5ae66c79990300c1`  
		Last Modified: Sat, 19 Dec 2026 02:41:16 GMT  
		Size: 16.1 KB (16085 bytes)  
		MIME: application/vnd.in-toto+json

### `chronograf:1.11` - linux; arm64 variant v8

```console
$ docker pull chronograf@sha256:dd577c30e8f8c5bd269f5bbfd3e9df45c65564a6aebf1819abe9693b5ff23517
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.7 MB (93731726 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d90f0b1c5ce1b75ff079149ef386fc0e506858686e37d7d93ef6a2d74fc679ea`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:45:18 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 02:45:25 GMT
ENV CHRONOGRAF_VERSION=1.11.9
# Sat, 19 Dec 2026 02:45:25 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:45:25 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Sat, 19 Dec 2026 02:45:25 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Sat, 19 Dec 2026 02:45:25 GMT
EXPOSE map[8888/tcp:{}]
# Sat, 19 Dec 2026 02:45:25 GMT
VOLUME [/var/lib/chronograf]
# Sat, 19 Dec 2026 02:45:25 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:45:25 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:45:25 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df0c3b33c47c32db982ddeb29cbcbc5c883cca98482bb460e98e6ddce9f345be`  
		Last Modified: Sat, 19 Dec 2026 02:45:38 GMT  
		Size: 7.5 MB (7515225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab898572816d23ffe44e48b8516cfbeba2908a75baa67629fe0109e7d0640687`  
		Last Modified: Sat, 19 Dec 2026 02:45:40 GMT  
		Size: 58.0 MB (58037908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8867a5a2be94991489c092aaaae35c60fc2e00ed42f6224533fa1a1891a54eb`  
		Last Modified: Sat, 19 Dec 2026 02:45:38 GMT  
		Size: 12.3 KB (12251 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13a8f2dcfefa887b8697c29a32c36b84d46a85ba5a730570251ff9c68d195db0`  
		Last Modified: Sat, 19 Dec 2026 02:45:38 GMT  
		Size: 11.9 KB (11911 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:964f049a26aa79dc90e6f6f0682463eda3102f8f714ec5d6f7044776379a6261`  
		Last Modified: Sat, 19 Dec 2026 02:45:39 GMT  
		Size: 316.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.11` - unknown; unknown

```console
$ docker pull chronograf@sha256:cf8fbcbe18f8972801b71d163e26c3dc8caf001fcb9b30f6cd804cae3e666bdf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3155434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84044e622af847dbe8fa8154d6e5e2188368623c8b97d4d9470e897c23cd428b`

```dockerfile
```

-	Layers:
	-	`sha256:5825561ca9537e5ee9c98a8555a234de70a7a9c7fbcc68f8c578466c24984f7f`  
		Last Modified: Sat, 19 Dec 2026 02:45:38 GMT  
		Size: 3.1 MB (3139244 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53bb36f7b379e7eb66e526517d7565a71d5b93867bc463b9ad4f5fba181ff1a7`  
		Last Modified: Sat, 19 Dec 2026 02:45:38 GMT  
		Size: 16.2 KB (16190 bytes)  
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
$ docker pull chronograf@sha256:4e7605fd446db1e3a3735dd204b45bc3f6a898de58478b1c80cbdbb5a83925c1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `chronograf:1.11.9` - linux; amd64

```console
$ docker pull chronograf@sha256:62c799c9708fcbc8c99c21dbbd75c115e297cfd0921ee0441f844232ee4752e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **97.1 MB (97088517 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85872dd20647dd32bda840430abedf8c9c1b618fbe1120b146f250562127bd7b`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:57 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 02:41:04 GMT
ENV CHRONOGRAF_VERSION=1.11.9
# Sat, 19 Dec 2026 02:41:04 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:41:04 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Sat, 19 Dec 2026 02:41:04 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Sat, 19 Dec 2026 02:41:04 GMT
EXPOSE map[8888/tcp:{}]
# Sat, 19 Dec 2026 02:41:04 GMT
VOLUME [/var/lib/chronograf]
# Sat, 19 Dec 2026 02:41:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:41:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:41:04 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f64722ce29cd35687e16cd3f10f75def8acbe158b4bbd0b23cf41c1cf283a88`  
		Last Modified: Sat, 19 Dec 2026 02:41:17 GMT  
		Size: 7.7 MB (7704268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b92ab664af920940cfdb20a46c9cdfac5833fd61e727129a00d7b3ac20d1eed7`  
		Last Modified: Sat, 19 Dec 2026 02:41:19 GMT  
		Size: 61.1 MB (61105994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03c3785285a3cbb4d65a0a434a4555be6b49ad1d26290273cc3bccf293d327be`  
		Last Modified: Sat, 19 Dec 2026 02:41:16 GMT  
		Size: 12.2 KB (12248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d437f10eb057685df8fd8f3d20ee30e6b4ecc81e53a544cdbc894d2e90653f6f`  
		Last Modified: Sat, 19 Dec 2026 02:41:16 GMT  
		Size: 11.9 KB (11908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dccae13c248f02a9848492ef359777ed06c619599fa379bb2246fff5faf49d1e`  
		Last Modified: Sat, 19 Dec 2026 02:41:17 GMT  
		Size: 316.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.11.9` - unknown; unknown

```console
$ docker pull chronograf@sha256:af0a650843ec627f7daa1a390313e50ff8fc5851f1e4033c34fc49ede5db548b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3159096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b7dbaa547ab5a908d475a685bbc93b310152b20cae9451ac1bb0228bc8e7892`

```dockerfile
```

-	Layers:
	-	`sha256:ff05f9c9a425443677b8ac7a1649dbd30a21a8f6ee515f03a5ecf1d214de3881`  
		Last Modified: Sat, 19 Dec 2026 02:41:17 GMT  
		Size: 3.1 MB (3143011 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d642b8385a0fe63b14b1e9a7aa2fd3a91c42bce3d43acb6f5ae66c79990300c1`  
		Last Modified: Sat, 19 Dec 2026 02:41:16 GMT  
		Size: 16.1 KB (16085 bytes)  
		MIME: application/vnd.in-toto+json

### `chronograf:1.11.9` - linux; arm64 variant v8

```console
$ docker pull chronograf@sha256:dd577c30e8f8c5bd269f5bbfd3e9df45c65564a6aebf1819abe9693b5ff23517
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.7 MB (93731726 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d90f0b1c5ce1b75ff079149ef386fc0e506858686e37d7d93ef6a2d74fc679ea`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:45:18 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 02:45:25 GMT
ENV CHRONOGRAF_VERSION=1.11.9
# Sat, 19 Dec 2026 02:45:25 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:45:25 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Sat, 19 Dec 2026 02:45:25 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Sat, 19 Dec 2026 02:45:25 GMT
EXPOSE map[8888/tcp:{}]
# Sat, 19 Dec 2026 02:45:25 GMT
VOLUME [/var/lib/chronograf]
# Sat, 19 Dec 2026 02:45:25 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:45:25 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:45:25 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df0c3b33c47c32db982ddeb29cbcbc5c883cca98482bb460e98e6ddce9f345be`  
		Last Modified: Sat, 19 Dec 2026 02:45:38 GMT  
		Size: 7.5 MB (7515225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab898572816d23ffe44e48b8516cfbeba2908a75baa67629fe0109e7d0640687`  
		Last Modified: Sat, 19 Dec 2026 02:45:40 GMT  
		Size: 58.0 MB (58037908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8867a5a2be94991489c092aaaae35c60fc2e00ed42f6224533fa1a1891a54eb`  
		Last Modified: Sat, 19 Dec 2026 02:45:38 GMT  
		Size: 12.3 KB (12251 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13a8f2dcfefa887b8697c29a32c36b84d46a85ba5a730570251ff9c68d195db0`  
		Last Modified: Sat, 19 Dec 2026 02:45:38 GMT  
		Size: 11.9 KB (11911 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:964f049a26aa79dc90e6f6f0682463eda3102f8f714ec5d6f7044776379a6261`  
		Last Modified: Sat, 19 Dec 2026 02:45:39 GMT  
		Size: 316.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:1.11.9` - unknown; unknown

```console
$ docker pull chronograf@sha256:cf8fbcbe18f8972801b71d163e26c3dc8caf001fcb9b30f6cd804cae3e666bdf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3155434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84044e622af847dbe8fa8154d6e5e2188368623c8b97d4d9470e897c23cd428b`

```dockerfile
```

-	Layers:
	-	`sha256:5825561ca9537e5ee9c98a8555a234de70a7a9c7fbcc68f8c578466c24984f7f`  
		Last Modified: Sat, 19 Dec 2026 02:45:38 GMT  
		Size: 3.1 MB (3139244 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53bb36f7b379e7eb66e526517d7565a71d5b93867bc463b9ad4f5fba181ff1a7`  
		Last Modified: Sat, 19 Dec 2026 02:45:38 GMT  
		Size: 16.2 KB (16190 bytes)  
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
$ docker pull chronograf@sha256:4e7605fd446db1e3a3735dd204b45bc3f6a898de58478b1c80cbdbb5a83925c1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `chronograf:latest` - linux; amd64

```console
$ docker pull chronograf@sha256:62c799c9708fcbc8c99c21dbbd75c115e297cfd0921ee0441f844232ee4752e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **97.1 MB (97088517 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85872dd20647dd32bda840430abedf8c9c1b618fbe1120b146f250562127bd7b`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:57 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 02:41:04 GMT
ENV CHRONOGRAF_VERSION=1.11.9
# Sat, 19 Dec 2026 02:41:04 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:41:04 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Sat, 19 Dec 2026 02:41:04 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Sat, 19 Dec 2026 02:41:04 GMT
EXPOSE map[8888/tcp:{}]
# Sat, 19 Dec 2026 02:41:04 GMT
VOLUME [/var/lib/chronograf]
# Sat, 19 Dec 2026 02:41:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:41:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:41:04 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f64722ce29cd35687e16cd3f10f75def8acbe158b4bbd0b23cf41c1cf283a88`  
		Last Modified: Sat, 19 Dec 2026 02:41:17 GMT  
		Size: 7.7 MB (7704268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b92ab664af920940cfdb20a46c9cdfac5833fd61e727129a00d7b3ac20d1eed7`  
		Last Modified: Sat, 19 Dec 2026 02:41:19 GMT  
		Size: 61.1 MB (61105994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03c3785285a3cbb4d65a0a434a4555be6b49ad1d26290273cc3bccf293d327be`  
		Last Modified: Sat, 19 Dec 2026 02:41:16 GMT  
		Size: 12.2 KB (12248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d437f10eb057685df8fd8f3d20ee30e6b4ecc81e53a544cdbc894d2e90653f6f`  
		Last Modified: Sat, 19 Dec 2026 02:41:16 GMT  
		Size: 11.9 KB (11908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dccae13c248f02a9848492ef359777ed06c619599fa379bb2246fff5faf49d1e`  
		Last Modified: Sat, 19 Dec 2026 02:41:17 GMT  
		Size: 316.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:latest` - unknown; unknown

```console
$ docker pull chronograf@sha256:af0a650843ec627f7daa1a390313e50ff8fc5851f1e4033c34fc49ede5db548b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3159096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b7dbaa547ab5a908d475a685bbc93b310152b20cae9451ac1bb0228bc8e7892`

```dockerfile
```

-	Layers:
	-	`sha256:ff05f9c9a425443677b8ac7a1649dbd30a21a8f6ee515f03a5ecf1d214de3881`  
		Last Modified: Sat, 19 Dec 2026 02:41:17 GMT  
		Size: 3.1 MB (3143011 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d642b8385a0fe63b14b1e9a7aa2fd3a91c42bce3d43acb6f5ae66c79990300c1`  
		Last Modified: Sat, 19 Dec 2026 02:41:16 GMT  
		Size: 16.1 KB (16085 bytes)  
		MIME: application/vnd.in-toto+json

### `chronograf:latest` - linux; arm64 variant v8

```console
$ docker pull chronograf@sha256:dd577c30e8f8c5bd269f5bbfd3e9df45c65564a6aebf1819abe9693b5ff23517
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.7 MB (93731726 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d90f0b1c5ce1b75ff079149ef386fc0e506858686e37d7d93ef6a2d74fc679ea`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["chronograf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:45:18 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apt-get update && apt-get install -y gnupg ca-certificates dirmngr --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 02:45:25 GMT
ENV CHRONOGRAF_VERSION=1.11.9
# Sat, 19 Dec 2026 02:45:25 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     set -x &&     apt-get update && apt-get install -y ca-certificates curl --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc" &&     curl -SLO "https://dl.influxdata.com/chronograf/releases/chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb" &&     gpg --batch --verify chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb.asc chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     dpkg -i chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb &&     rm -f chronograf_${CHRONOGRAF_VERSION}_${ARCH}.deb* &&     apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:45:25 GMT
COPY LICENSE /usr/share/chronograf/LICENSE # buildkit
# Sat, 19 Dec 2026 02:45:25 GMT
COPY agpl-3.0.md /usr/share/chronograf/agpl-3.0.md # buildkit
# Sat, 19 Dec 2026 02:45:25 GMT
EXPOSE map[8888/tcp:{}]
# Sat, 19 Dec 2026 02:45:25 GMT
VOLUME [/var/lib/chronograf]
# Sat, 19 Dec 2026 02:45:25 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:45:25 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:45:25 GMT
CMD ["chronograf"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df0c3b33c47c32db982ddeb29cbcbc5c883cca98482bb460e98e6ddce9f345be`  
		Last Modified: Sat, 19 Dec 2026 02:45:38 GMT  
		Size: 7.5 MB (7515225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab898572816d23ffe44e48b8516cfbeba2908a75baa67629fe0109e7d0640687`  
		Last Modified: Sat, 19 Dec 2026 02:45:40 GMT  
		Size: 58.0 MB (58037908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8867a5a2be94991489c092aaaae35c60fc2e00ed42f6224533fa1a1891a54eb`  
		Last Modified: Sat, 19 Dec 2026 02:45:38 GMT  
		Size: 12.3 KB (12251 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13a8f2dcfefa887b8697c29a32c36b84d46a85ba5a730570251ff9c68d195db0`  
		Last Modified: Sat, 19 Dec 2026 02:45:38 GMT  
		Size: 11.9 KB (11911 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:964f049a26aa79dc90e6f6f0682463eda3102f8f714ec5d6f7044776379a6261`  
		Last Modified: Sat, 19 Dec 2026 02:45:39 GMT  
		Size: 316.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `chronograf:latest` - unknown; unknown

```console
$ docker pull chronograf@sha256:cf8fbcbe18f8972801b71d163e26c3dc8caf001fcb9b30f6cd804cae3e666bdf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3155434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84044e622af847dbe8fa8154d6e5e2188368623c8b97d4d9470e897c23cd428b`

```dockerfile
```

-	Layers:
	-	`sha256:5825561ca9537e5ee9c98a8555a234de70a7a9c7fbcc68f8c578466c24984f7f`  
		Last Modified: Sat, 19 Dec 2026 02:45:38 GMT  
		Size: 3.1 MB (3139244 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53bb36f7b379e7eb66e526517d7565a71d5b93867bc463b9ad4f5fba181ff1a7`  
		Last Modified: Sat, 19 Dec 2026 02:45:38 GMT  
		Size: 16.2 KB (16190 bytes)  
		MIME: application/vnd.in-toto+json
