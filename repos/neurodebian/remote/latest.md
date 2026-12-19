## `neurodebian:latest`

```console
$ docker pull neurodebian@sha256:4d176577fdd8f46e32ec14289af9bd2d4800d3c5eb93a5ee788ff0be19e8a725
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:latest` - linux; amd64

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

### `neurodebian:latest` - unknown; unknown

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

### `neurodebian:latest` - linux; arm64 variant v8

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

### `neurodebian:latest` - unknown; unknown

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

### `neurodebian:latest` - linux; 386

```console
$ docker pull neurodebian@sha256:ccdd5f847cab04ec76a73cc93d5431cfa75ea602219a5d886472409ad7a18ccd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.5 MB (61487270 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83de8f28433d20d4551ae039bef28bc6be14ee207908c856578b427d90bbcba6`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:41:52 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:41:52 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Tue, 24 Nov 2026 04:41:52 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Tue, 24 Nov 2026 04:41:56 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:9af4383b67e6d57ef0b9b950c7fd66e6f3be9666b3ba1dfd64327e86ab4a7c8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 50.9 MB (50925445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e59495aa700b827199d6242ccbaac37e97662ef3173b368e97877b7d10cdff9`  
		Last Modified: Tue, 24 Nov 2026 04:42:03 GMT  
		Size: 10.5 MB (10468184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd3436360dd824461b1c68255474e447b5f8866fc343cf299a2d6fc7a5d3d4cf`  
		Last Modified: Tue, 24 Nov 2026 04:42:02 GMT  
		Size: 2.6 KB (2631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abb8fec9bc472500ada51c9e156ce3e00f42372781f3408c3e1038f8d11a0b9f`  
		Last Modified: Tue, 24 Nov 2026 04:42:03 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:521ee35b59b9f19dbe7cb0f6307a311749f100ddb459183f57707732709a2c32`  
		Last Modified: Tue, 24 Nov 2026 04:42:03 GMT  
		Size: 90.7 KB (90741 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:latest` - unknown; unknown

```console
$ docker pull neurodebian@sha256:a3e9e2da2e544f23a7a9cc0891f2f1808d8f4ae24fb4bbad1a9fc0616b2905b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3635498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0dbabf22e9e68b78ba4a1345701ccb7c81092d5c2fe31f65e5302b7e4e3023c5`

```dockerfile
```

-	Layers:
	-	`sha256:c41ef32451d69c4edaf35bacc1b5188d054a66027d87538becac44f5a9c06fa0`  
		Last Modified: Tue, 24 Nov 2026 04:42:03 GMT  
		Size: 3.6 MB (3621281 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:64d3815c6afa123e6f58974e19f603d623d3f5bb27012f178e1b7ab731cf2a2f`  
		Last Modified: Tue, 24 Nov 2026 04:42:03 GMT  
		Size: 14.2 KB (14217 bytes)  
		MIME: application/vnd.in-toto+json
