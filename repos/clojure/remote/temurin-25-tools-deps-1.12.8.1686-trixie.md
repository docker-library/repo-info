## `clojure:temurin-25-tools-deps-1.12.8.1686-trixie`

```console
$ docker pull clojure@sha256:df149743cd2f12a932df83c256425ee46eaa3c98132ebebbda447731d9928c44
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:0645e4ee1c1c69e62c4301c37d8e1e71c342b1fa987ff34d7e860d2460b899a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.2 MB (228175184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d845a9c5888237987928f1c06223c2b8173a7ae962df4a84045e3b3005551fe6`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:30:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:30:50 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:30:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:30:50 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:30:50 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:31:05 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:31:05 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:31:05 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:31:05 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:31:05 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7550bd5bf98696ecbb9cdf7dbd560092db65efec0114e8f6dad11feeabd3b1ef`  
		Last Modified: Mon, 07 Dec 2026 21:31:25 GMT  
		Size: 92.6 MB (92613953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98e211fc2686ec3a08e841d26142ac6b5bb71a5a44966347a2bffdfe5b7e27c7`  
		Last Modified: Mon, 07 Dec 2026 21:31:25 GMT  
		Size: 86.2 MB (86150403 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71cffa5898ed9b911b5193d368b389ebd508c2af6645d1eaf7f0cc9e829532c1`  
		Last Modified: Mon, 07 Dec 2026 21:31:22 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7bf5025da562330803b70956ad2535917c9d610ab62716bb34bb1f478844fd0`  
		Last Modified: Mon, 07 Dec 2026 21:31:22 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:2e6d9b9a643f4351c6ea375c600078461915c157d10af1d76a700f791049af25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7460654 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f26f75e9bb4b78a9b1bd37a86083f82000f8fffd4fd6ff456da9f731c9baffdd`

```dockerfile
```

-	Layers:
	-	`sha256:780cebedb0cbf2f9f046549cf72f0165bd53d2c02a6c5e4a0a8dc68aae34e894`  
		Last Modified: Mon, 07 Dec 2026 21:31:22 GMT  
		Size: 7.4 MB (7444085 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fb0f2c79721074fec45df45f83cb4e16a4a7ce9f603e4b62d1ba4df442139325`  
		Last Modified: Mon, 07 Dec 2026 21:31:22 GMT  
		Size: 16.6 KB (16569 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:4d48cb7c695bb2e1160eb30c6772be6a34a2b1e66fa6164bb3b91a14b35a26a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **227.7 MB (227652531 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7c21ba3484bcddc5cdb82ed5a2d02131ac95a1581c62f205cf7bfb405eb77fe`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:30:44 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:30:44 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:30:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:30:44 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:30:44 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:31:02 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:31:02 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:31:02 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:31:02 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:31:02 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:877ec1b8695bff736e6d28965dd906016b38be77c8935907bd82ef83076ee681`  
		Last Modified: Mon, 07 Dec 2026 21:31:25 GMT  
		Size: 91.6 MB (91553947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:747b425af3f38e8d9579efdddb9d6e355e04611c05a094633368784c34490e68`  
		Last Modified: Mon, 07 Dec 2026 21:31:25 GMT  
		Size: 86.3 MB (86326958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e21a68ace7483bc6a1a272e76e6ebe8683507ee40a411c65707c39215c5f792`  
		Last Modified: Mon, 07 Dec 2026 21:31:21 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2440f2b74ca72ba803e59c4b7b7a2a16ec27e1396d925e336194fa24dc7f0be`  
		Last Modified: Mon, 07 Dec 2026 21:31:21 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:1ff255be45c0cc152b7a7f93e2b4c723747fd2d1bc32a47e2365f3084da0a74e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7467210 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:014c8b68df8b7cf2981d0b7b43211ad3a24bc2c98ca485ebe6e124403d2724b8`

```dockerfile
```

-	Layers:
	-	`sha256:d63c0dd57334dd1f0bcc71c417907bc8fee1a26f15c2b1b6782cce95ab26ae39`  
		Last Modified: Mon, 07 Dec 2026 21:31:22 GMT  
		Size: 7.5 MB (7450499 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:19489075c1c3501ab15dd910b7b349a5b8d23f334be31106aad51271a666a2f1`  
		Last Modified: Mon, 07 Dec 2026 21:31:21 GMT  
		Size: 16.7 KB (16711 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:a26b3d1fdadcecf5db0b3ddbbfeb83322f765240deac099ecacd72f984b4dcbb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **235.2 MB (235159577 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98515cab8c12143f9a70283911ae3d229c889ea365d6ebe6e51fa355e24df77e`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:25:42 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:25:42 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:25:42 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:25:42 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Wed, 02 Dec 2026 08:25:42 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:48:44 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:48:45 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:48:46 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:48:46 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:48:46 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:039c5215aa7e341edd1ff6be450510d966477b32bbbd234e43e658cf751b5405`  
		Last Modified: Wed, 02 Dec 2026 08:29:44 GMT  
		Size: 90.1 MB (90119604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61dfffd4f1767aadf6ab70735b07f1c67b8071044fa44ca6628cbaffcff7f75b`  
		Last Modified: Mon, 07 Dec 2026 21:49:34 GMT  
		Size: 91.8 MB (91808588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:437c8ec4d906558ced6142493868161020c9b5deccc15bb6eea7fd17bc3e80f9`  
		Last Modified: Mon, 07 Dec 2026 21:49:31 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f65b056aa875808426deed6ad17f1e2a963c16a903e77dfd5c58177f7db8169`  
		Last Modified: Mon, 07 Dec 2026 21:49:31 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:755b457b30ec72905b3bf099c8466d4a4fd0930eb792c971eb485df1250f0b22
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7446592 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff8071ab571c9ab81aab5ae2ad25cf247ab152fde4433ae9a4c2a6c022d9cb3c`

```dockerfile
```

-	Layers:
	-	`sha256:f41c91541851e3a94a4afd6f48ff3db1d94f5107158a3457d450c1e6bcc2a205`  
		Last Modified: Mon, 07 Dec 2026 21:49:31 GMT  
		Size: 7.4 MB (7429963 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3709b640610acf9f9fbfbea060cee8b261f07d45d0d70c1b041cfc28996cebd7`  
		Last Modified: Mon, 07 Dec 2026 21:49:31 GMT  
		Size: 16.6 KB (16629 bytes)  
		MIME: application/vnd.in-toto+json
