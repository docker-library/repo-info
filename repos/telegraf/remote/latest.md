## `telegraf:latest`

```console
$ docker pull telegraf@sha256:ee9a722c3624091e0cd106ebcd3197924d5f54c329f9011c3a392abf96790c6e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:latest` - linux; amd64

```console
$ docker pull telegraf@sha256:f3b7daac8bab37ee375181d33da63a19cdd61e330816a45cdf45898192c04bb7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **185.6 MB (185646167 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:377858c2e704c72da2d24f40ad130b87d313f8313d688f8efc8de00ad891878b`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:44:14 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:44:15 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 03:44:20 GMT
ENV TELEGRAF_VERSION=1.41.0
# Sat, 19 Dec 2026 03:44:20 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Sat, 19 Dec 2026 03:44:20 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Sat, 19 Dec 2026 03:44:20 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:44:20 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Sat, 19 Dec 2026 03:44:20 GMT
CMD ["telegraf"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1c487b06f057da97fe097ea2271943cf6465ad9f212015c057d822f9d2562d9`  
		Last Modified: Sat, 19 Dec 2026 03:44:43 GMT  
		Size: 19.3 MB (19290683 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b37049750823b33b614d95d5feb0809f43ee5ec89cd6f000d16ff65899c7ed`  
		Last Modified: Sat, 19 Dec 2026 03:44:42 GMT  
		Size: 5.1 KB (5059 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fee9a5fc27281767d47a805af483acbe90d6d0fc9f4b53d173c2a714bde2b0f2`  
		Last Modified: Sat, 19 Dec 2026 03:44:45 GMT  
		Size: 93.9 MB (93942695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4c0734fbcf534a2a6f1d482a8b2d6212732dd7c296bba647f3a710f4361b3e3`  
		Last Modified: Sat, 19 Dec 2026 03:44:42 GMT  
		Size: 640.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:latest` - unknown; unknown

```console
$ docker pull telegraf@sha256:0c2cabc28d766c2682984fe9ca3cddcd1130502a8349ffc2e6f4b0709c59c999
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7544158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:508053c9ba9b84ec78204ba958c6a29f3556ab1b48d5f177f1c87d2e717101d3`

```dockerfile
```

-	Layers:
	-	`sha256:577dc92f2a30f160b7fb867d04ff1d28dfa8efb2280df8bc1b989253c1d01eda`  
		Last Modified: Sat, 19 Dec 2026 03:44:43 GMT  
		Size: 7.5 MB (7529388 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c655a0a4959aaddd8f504c1cd14982f4b0e79efa458e5c707a84b1aaa51cadf7`  
		Last Modified: Sat, 19 Dec 2026 03:44:42 GMT  
		Size: 14.8 KB (14770 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:latest` - linux; arm variant v7

```console
$ docker pull telegraf@sha256:25b88c692ad8d5fa7173bc68a6914030467ddfd44c63c1ff18e01b9f844a2539
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **171.4 MB (171401009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac7d48ab9783b59c1339b13fe82afaf53697ca8fd24906aed3f1d8288bd874c6`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:18:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:46:24 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:46:25 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 04:46:31 GMT
ENV TELEGRAF_VERSION=1.41.0
# Sat, 19 Dec 2026 04:46:31 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Sat, 19 Dec 2026 04:46:31 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Sat, 19 Dec 2026 04:46:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 04:46:31 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Sat, 19 Dec 2026 04:46:31 GMT
CMD ["telegraf"]
```

-	Layers:
	-	`sha256:766fc48bba9e646f0893b8fb21c8c4ca716cc5619338ad7c38029678c716ec16`  
		Last Modified: Sat, 19 Dec 2026 01:15:02 GMT  
		Size: 44.2 MB (44241637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48861370a35c70ab0c13ad494c9cb012361f8f4666472169fcb043e6e50e8706`  
		Last Modified: Sat, 19 Dec 2026 03:19:01 GMT  
		Size: 21.8 MB (21769665 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee093c66186a0e20aab6e5138e8d4de1df0c71d96db1fff2a9f92f20e5e5f9b0`  
		Last Modified: Sat, 19 Dec 2026 04:46:54 GMT  
		Size: 18.0 MB (17961269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9bb19adda31034e152337a62e0bed92c6f3c8259fdeef83b1c4c0421036a7b4e`  
		Last Modified: Sat, 19 Dec 2026 04:46:54 GMT  
		Size: 5.1 KB (5069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58e5bf2359f38aadf5c01bdc558eb7f17016efe2cee6a3b56df7dc5f4cccda45`  
		Last Modified: Sat, 19 Dec 2026 04:46:56 GMT  
		Size: 87.4 MB (87422727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac54d17b60deba062d4e062e56433fc87315b0f87731e2009fa82f3a0d0b4d76`  
		Last Modified: Sat, 19 Dec 2026 04:46:54 GMT  
		Size: 642.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:latest` - unknown; unknown

```console
$ docker pull telegraf@sha256:56d7d12edfff2f17b393f173cb22f4217daea4d55cda42287141394a12b9ab28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7533813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c48645bcbf521eab98c9b7f44c879d9345e2777ac3675a6ef2a17dccec907219`

```dockerfile
```

-	Layers:
	-	`sha256:3b5f4a0b1d1d4b479b826ed66055b1a51fa6da6f56c2b1dd1b668b6c30f9ef52`  
		Last Modified: Sat, 19 Dec 2026 04:46:54 GMT  
		Size: 7.5 MB (7518946 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71028902366b60c544dafa5e6300d83a67c899d2fd02cf7504243f126de55216`  
		Last Modified: Sat, 19 Dec 2026 04:46:54 GMT  
		Size: 14.9 KB (14867 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:latest` - linux; arm64 variant v8

```console
$ docker pull telegraf@sha256:0e45cb704dcb55c43543ee392f8349ff82f5c0b05d1f82bc9dbda83410eeac1f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **174.9 MB (174942590 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c7b53d114057eb8b2aba1300c031e9d8bf77aeb73de23cf179c7f9415bfdbbf`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:56:50 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:56:51 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 03:56:56 GMT
ENV TELEGRAF_VERSION=1.41.0
# Sat, 19 Dec 2026 03:56:56 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Sat, 19 Dec 2026 03:56:56 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Sat, 19 Dec 2026 03:56:56 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:56:56 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Sat, 19 Dec 2026 03:56:56 GMT
CMD ["telegraf"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2dcdbb83190b2982a74ce37cdad0665e06f439777b45bcda1ad8ded3889116`  
		Last Modified: Sat, 19 Dec 2026 02:45:05 GMT  
		Size: 23.4 MB (23440423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:287903b49027984bfa45a9fd5cf8bf05d603bf0b881763dd222d6c029dc1a9e1`  
		Last Modified: Sat, 19 Dec 2026 03:57:20 GMT  
		Size: 19.2 MB (19194123 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2505c39b89890c83ba0f06cfd561831023e68c007539d51fb9f78ea0dc1d69c4`  
		Last Modified: Sat, 19 Dec 2026 03:57:19 GMT  
		Size: 5.1 KB (5068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:392d1ffc175d7ba5a3883ab961999eb870c2a8079545fc786478a202a447ac77`  
		Last Modified: Sat, 19 Dec 2026 03:57:21 GMT  
		Size: 83.9 MB (83870999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cdd204b9350456b8e99039bf6b0be7ce914f3432fdb67ff7872020c9230ce98`  
		Last Modified: Sat, 19 Dec 2026 03:57:19 GMT  
		Size: 640.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:latest` - unknown; unknown

```console
$ docker pull telegraf@sha256:b79648a2ac9839d7359f20d73e1dc1f80c0c5879a97c787b63f186af7aecd420
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7539116 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f6cf651acf710e36dc3ffd277a4f99573358117bfe0003d2cb8ce29bbaec293`

```dockerfile
```

-	Layers:
	-	`sha256:e51f69c812b6c1e0d0e50afaff7f82bf96777369d73a12468f5ae458cfb64028`  
		Last Modified: Sat, 19 Dec 2026 03:57:19 GMT  
		Size: 7.5 MB (7524224 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ece6607d6a86af43880a8297373a74a33fce6bc9f94136928c47d141e8783aff`  
		Last Modified: Sat, 19 Dec 2026 03:57:18 GMT  
		Size: 14.9 KB (14892 bytes)  
		MIME: application/vnd.in-toto+json
