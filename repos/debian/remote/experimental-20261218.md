## `debian:experimental-20261218`

```console
$ docker pull debian@sha256:4d9d37b0c241320e4721b4e5e780e3048dde1560c1a5a928efb8dde441b02b46
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `debian:experimental-20261218` - linux; amd64

```console
$ docker pull debian@sha256:ccb80e663917e10ee72f17ff9b25709ff8b936e4aaa102333d7b8b49a83a7d29
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.0 MB (53040429 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:866ad2ef2380b3dda03459705508fe0fe3a5fac8076c662ae90c5ca742c319dd`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'unstable' '@1797552000'
# Sat, 19 Dec 2026 02:13:32 GMT
RUN echo 'deb http://deb.debian.org/debian experimental main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:239035266c15be5fa240b297f66c2e2fa8e81718cbf0f245ef0fc5e1d9330ade`  
		Last Modified: Sat, 19 Dec 2026 01:16:42 GMT  
		Size: 53.0 MB (53040209 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:497232bd27cf43dc8aafaacfe3983bf157b33b2feb9ac5928a5ce8c49fc0047e`  
		Last Modified: Sat, 19 Dec 2026 02:13:39 GMT  
		Size: 220.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:experimental-20261218` - unknown; unknown

```console
$ docker pull debian@sha256:d8d88a9dfb4de27900755830fc1bf0858632e9ebad88e5238fa9745a6031c06d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3348787 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e9bf1813cddbd1037ba3c02cc82488107d1995ec09942cb72abfb41bc334e0f`

```dockerfile
```

-	Layers:
	-	`sha256:818cc1200ba394fdd77d2ad0a0e59272daaf52bd07d743b6db222e398fd21b3f`  
		Last Modified: Sat, 19 Dec 2026 02:13:39 GMT  
		Size: 3.3 MB (3342686 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a3df226cfe597e8eccbd2825443cf6c9b00e1f23b748a16313aa1860a56a6451`  
		Last Modified: Sat, 19 Dec 2026 02:13:38 GMT  
		Size: 6.1 KB (6101 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:experimental-20261218` - linux; arm64 variant v8

```console
$ docker pull debian@sha256:16a164a9acfada1e8aaaa443e93d4ad385527435d9400e6e490777dee6386ac7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.1 MB (52108514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63c6afd552f27007fd64b111b287499f76c82691219eb060d6e4bc95378ffca4`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'unstable' '@1797552000'
# Sat, 19 Dec 2026 02:12:56 GMT
RUN echo 'deb http://deb.debian.org/debian experimental main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:b282b35d54a56d06629309a324c2864324856a862585a87cbb75a0951415b246`  
		Last Modified: Sat, 19 Dec 2026 01:16:31 GMT  
		Size: 52.1 MB (52108293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:014ab3f59211807a304bd8722077644da96ffba978a89524919365ff949aa9db`  
		Last Modified: Sat, 19 Dec 2026 02:13:02 GMT  
		Size: 221.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:experimental-20261218` - unknown; unknown

```console
$ docker pull debian@sha256:02311f82d161071ea7b37e045d9dfa3a88cc6b0f03ea01fa152f27b7a9f4a98c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3351840 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a03adbd500a40addfe7f67e155e56f1799e9c69e42da9afc81164a8ebca970b`

```dockerfile
```

-	Layers:
	-	`sha256:f36f6ed8aeb4d8f2d41983d4f28be519c127543ab1318ea881838fb08de046b4`  
		Last Modified: Sat, 19 Dec 2026 02:13:02 GMT  
		Size: 3.3 MB (3345659 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2d118ff7b562e147ed262db8be52de4e29886a4d7d81d839c8b47333c91b54da`  
		Last Modified: Sat, 19 Dec 2026 02:13:02 GMT  
		Size: 6.2 KB (6181 bytes)  
		MIME: application/vnd.in-toto+json
