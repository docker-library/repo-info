## `neurodebian:trixie`

```console
$ docker pull neurodebian@sha256:e3fe3dc4f5f7e1e0595c73133dd7893260dd950596e5bdbf390ed2fd60d826d8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:trixie` - linux; amd64

```console
$ docker pull neurodebian@sha256:aba4c26321fae09c347bdda84a2cdb9264e2d714a96419086e834b39814e6685
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.9 MB (59891476 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6b6e600ed44ed8706e349687e7adc20e1a90bbd5fbe8b92d40ed4980bd13e17`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:02 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:02 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:02 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:05 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f019496fb111aad9e01d8af71cc75276a8c91aaaf5ccf69ad4dde169b3654ee3`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 10.3 MB (10294162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c510fc64dad5e7f47a285da21491e1aabe60c3030f8f676ed92b4697160a02f`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 2.6 KB (2631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5eadf95448c5b2477b9a2950fe2d05e5cb2be709400717a5efbd09ed79132990`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fc62e1b81c5c32107c5fdc8ab4cbedcebda24cc78d309c31977df0cede4b414`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 90.4 KB (90421 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:trixie` - unknown; unknown

```console
$ docker pull neurodebian@sha256:09b4a5e243c1769e0852dab79ed506e7080d82e534109ee403d9ec059b288686
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3657852 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:194f583be0f97db5f2901f8c1f976058b4766c048f89ef8948601ea8fabc7254`

```dockerfile
```

-	Layers:
	-	`sha256:566d9bc0940f6370519685110872a9beb15795334ef7c2f16d2aea53fdf8bf94`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 3.6 MB (3643601 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:52df0e618d635f8756018b4b8be258467b07ab54323fe34da9f40bb75902ab54`  
		Last Modified: Sat, 19 Dec 2026 02:44:12 GMT  
		Size: 14.3 KB (14251 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:trixie` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:cc311331974a543166e509856867c5a21d9fd76924190c90ca49c0fb5974a6bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.0 MB (60040819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:498d7340d21e669e83b845b44b77df319306dcfadb965350486e8f7192d0dec2`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:48:14 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:14 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:15 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:18 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00b21dd348b5d4de8f0763705df3c1ad398a96f4d1a4dc6a8d2a382c61a6161a`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 10.1 MB (10078842 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7df555763912921a800828d84e5dc3d675e45bde6ae54f647b36ae8df734e713`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aec5cf3375c5fd18269235956a7f3ec10f6c9b1d9442caeb390d9d49c7914951`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3e0ceb53e8c20a3524e3400d395590a0c5f0f5d6434a15caf4c6f19abd556c1`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 91.0 KB (91010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:trixie` - unknown; unknown

```console
$ docker pull neurodebian@sha256:00980d02ec734ffc42fb677b58cd7d0e0d264527541614b42d569f36756d1740
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3658907 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd73333e25dff2f345207a8749ab99120d7c84f2382ce5e1b3730b72924d76ae`

```dockerfile
```

-	Layers:
	-	`sha256:6592a8c00476c7b632c4ce22e6fe1b1589b1911ccbe5051c33b130a3e29c5487`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 3.6 MB (3644519 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cac43d56f6df6153d14d9db250f49d212c736f4f1768fd66351876ccb67fff75`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 14.4 KB (14388 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:trixie` - linux; 386

```console
$ docker pull neurodebian@sha256:c88d147daa2595829050f35476985ec71d0053095d7e17041a41268cab0131f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.6 MB (61583351 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68b5e8027f6d64da24aac0417c9597a9b7ec8bf957aff873c032d580bdcb9e5e`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:47 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:47 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:43:47 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:43:52 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c044d5841740d397f153c31f83cf69c9ef1ec20d10f47ef392099f5b3dba15b9`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 10.5 MB (10468258 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b3d26db75c328d10f89da38938d7706571e4845f92b7e11b21ef3a7cf7ad2a5`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 2.6 KB (2631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bd0f74bc0399e984aad53ecb32f79129e075b27f634e718d381fbf96c49741d`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a036dd4c56994922b3c7959761da483dac7e680ea5992fcac3baa8b01e0416b9`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 90.8 KB (90763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:trixie` - unknown; unknown

```console
$ docker pull neurodebian@sha256:3f3765fffd4863e739044b010bd5ab81723ed5e9eb90c8e1f0abe45e54655b3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3655668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f06523ace555cf36afc4d83577d12529bb58fd43bc2b7c14999cac875311fed`

```dockerfile
```

-	Layers:
	-	`sha256:548ba80abaf592e5a8cebe12682a39642974e3e829545e073f1b9a6f2f41dea9`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 3.6 MB (3641450 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9112ff334854e8eec0f76930782296cab7477f9cce06f1622ae0c2f8e608526f`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 14.2 KB (14218 bytes)  
		MIME: application/vnd.in-toto+json
