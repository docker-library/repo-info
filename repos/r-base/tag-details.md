<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `r-base`

-	[`r-base:4.6.2`](#r-base462)
-	[`r-base:latest`](#r-baselatest)

## `r-base:4.6.2`

```console
$ docker pull r-base@sha256:f5160a355151f6970a71a8c21a86fce16ad01330b95e64a7b1e60b5c0f44560f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `r-base:4.6.2` - linux; amd64

```console
$ docker pull r-base@sha256:dc1feb021b58ae3b0cc00f0f6f8ff9f3403a56c80a9e3e6955a78ced50ad40eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **404.9 MB (404936410 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66adb70a896137955519308a910210c44a7211ea372216f5794cfc95a7f3a7b9`
-	Default Command: `["R"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'testing' '@1797552000'
# Sat, 19 Dec 2026 02:32:08 GMT
LABEL org.opencontainers.image.licenses=GPL-2.0-or-later org.opencontainers.image.source=https://github.com/rocker-org/rocker org.opencontainers.image.vendor=Rocker Project org.opencontainers.image.authors=Dirk Eddelbuettel <edd@debian.org>
# Sat, 19 Dec 2026 02:32:08 GMT
RUN useradd -s /bin/bash -m docker 	&& usermod -a -G staff docker # buildkit
# Sat, 19 Dec 2026 02:32:15 GMT
RUN apt-get update 	&& apt-get install -y --no-install-recommends 		ed 		less 		locales 		vim-tiny 		wget 		ca-certificates 		fonts-texgyre 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:32:16 GMT
RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen 	&& locale-gen en_US.utf8 	&& /usr/sbin/update-locale LANG=en_US.UTF-8 # buildkit
# Sat, 19 Dec 2026 02:32:16 GMT
ENV LC_ALL=en_US.UTF-8
# Sat, 19 Dec 2026 02:32:16 GMT
ENV LANG=en_US.UTF-8
# Sat, 19 Dec 2026 02:32:16 GMT
RUN echo "Types: deb" > /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "URIs: http://deb.debian.org/debian/" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Suites: sid" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Components: main" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg" >> /etc/apt/sources.list.d/debian-unstable.sources         && echo 'APT::Default-Release "testing";' > /etc/apt/apt.conf.d/default         && echo 'APT::Install-Recommends "false";' > /etc/apt/apt.conf.d/90local-no-recommends # buildkit
# Sat, 19 Dec 2026 02:32:16 GMT
ENV R_BASE_VERSION=4.6.2
# Sat, 19 Dec 2026 02:33:08 GMT
RUN apt-get update         && apt-get install -y -t unstable --no-install-recommends                 libopenblas0-pthread 		littler                 r-cran-docopt                 r-cran-littler 		r-base=${R_BASE_VERSION}-* 		r-base-dev=${R_BASE_VERSION}-*                 r-base-core=${R_BASE_VERSION}-* 		r-recommended=${R_BASE_VERSION}-* 	&& chown root:staff "/usr/local/lib/R/site-library" 	&& chmod g+ws "/usr/local/lib/R/site-library" 	&& ln -s /usr/lib/R/site-library/littler/examples/install.r /usr/local/bin/install.r 	&& ln -s /usr/lib/R/site-library/littler/examples/install2.r /usr/local/bin/install2.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installBioc.r /usr/local/bin/installBioc.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installDeps.r /usr/local/bin/installDeps.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installGithub.r /usr/local/bin/installGithub.r 	&& ln -s /usr/lib/R/site-library/littler/examples/testInstalled.r /usr/local/bin/testInstalled.r 	&& rm -rf /tmp/downloaded_packages/ /tmp/*.rds 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:33:08 GMT
CMD ["R"]
```

-	Layers:
	-	`sha256:55b9d059d5f22708d7c975d3968ba2b8ee6d7b556301c59032c3f7c95bd8c09b`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 51.1 MB (51091888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae736a87c0eacba25979b82520ea7fd2969545f0ed81ecadc6ff9eff30557508`  
		Last Modified: Sat, 19 Dec 2026 02:33:50 GMT  
		Size: 3.3 KB (3312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3deacaa8df84a756062d6537383561b0d1def9798c738afeae4aa8684b133cf9`  
		Last Modified: Sat, 19 Dec 2026 02:33:50 GMT  
		Size: 27.4 MB (27405910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bb1a0e97e5dbf19521f73b71b4b71634440d0832b512359ff84cffee3df145e`  
		Last Modified: Sat, 19 Dec 2026 02:33:50 GMT  
		Size: 868.7 KB (868666 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2683e298a7b4372237c0672cc5ae14c4a5b2efba919b65fc871a69e4de75a1ed`  
		Last Modified: Sat, 19 Dec 2026 02:33:50 GMT  
		Size: 421.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:149fba435da736c528fbad8ab1ad1a10a01c6d62f6bdd2581c261c617492382d`  
		Last Modified: Sat, 19 Dec 2026 02:33:56 GMT  
		Size: 325.6 MB (325566213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `r-base:4.6.2` - unknown; unknown

```console
$ docker pull r-base@sha256:2933bbfcbbe1cce684ed009292d9ca9ae1a991bf0d26579bfca0423953242a7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.2 MB (13234335 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf65fd66afc254a8dab8f4e24bd3e06dba43ee233fe765d851839630bfa2779a`

```dockerfile
```

-	Layers:
	-	`sha256:782f076bbde3970529149b1b90f865f8f2703f45096989a00448e0e79ec3ad48`  
		Last Modified: Sat, 19 Dec 2026 02:33:50 GMT  
		Size: 13.2 MB (13215175 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a00469315327764e2ceff344725f300ef9065c17e1763359eb93f9e3d92360b7`  
		Last Modified: Sat, 19 Dec 2026 02:33:50 GMT  
		Size: 19.2 KB (19160 bytes)  
		MIME: application/vnd.in-toto+json

### `r-base:4.6.2` - linux; arm64 variant v8

```console
$ docker pull r-base@sha256:58df8bf0e4701345e2d2dfdf9bf60b40bfb2b95a804d24b6974c4ae5beffe2ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **382.5 MB (382504586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab55e8eb95859c0e38a9bf361d3f0a6d3f022625753b24879d16a35e72b3778c`
-	Default Command: `["R"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'testing' '@1797552000'
# Sat, 19 Dec 2026 02:36:01 GMT
LABEL org.opencontainers.image.licenses=GPL-2.0-or-later org.opencontainers.image.source=https://github.com/rocker-org/rocker org.opencontainers.image.vendor=Rocker Project org.opencontainers.image.authors=Dirk Eddelbuettel <edd@debian.org>
# Sat, 19 Dec 2026 02:36:01 GMT
RUN useradd -s /bin/bash -m docker 	&& usermod -a -G staff docker # buildkit
# Sat, 19 Dec 2026 02:36:08 GMT
RUN apt-get update 	&& apt-get install -y --no-install-recommends 		ed 		less 		locales 		vim-tiny 		wget 		ca-certificates 		fonts-texgyre 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:36:10 GMT
RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen 	&& locale-gen en_US.utf8 	&& /usr/sbin/update-locale LANG=en_US.UTF-8 # buildkit
# Sat, 19 Dec 2026 02:36:10 GMT
ENV LC_ALL=en_US.UTF-8
# Sat, 19 Dec 2026 02:36:10 GMT
ENV LANG=en_US.UTF-8
# Sat, 19 Dec 2026 02:36:10 GMT
RUN echo "Types: deb" > /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "URIs: http://deb.debian.org/debian/" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Suites: sid" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Components: main" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg" >> /etc/apt/sources.list.d/debian-unstable.sources         && echo 'APT::Default-Release "testing";' > /etc/apt/apt.conf.d/default         && echo 'APT::Install-Recommends "false";' > /etc/apt/apt.conf.d/90local-no-recommends # buildkit
# Sat, 19 Dec 2026 02:36:10 GMT
ENV R_BASE_VERSION=4.6.2
# Sat, 19 Dec 2026 02:37:12 GMT
RUN apt-get update         && apt-get install -y -t unstable --no-install-recommends                 libopenblas0-pthread 		littler                 r-cran-docopt                 r-cran-littler 		r-base=${R_BASE_VERSION}-* 		r-base-dev=${R_BASE_VERSION}-*                 r-base-core=${R_BASE_VERSION}-* 		r-recommended=${R_BASE_VERSION}-* 	&& chown root:staff "/usr/local/lib/R/site-library" 	&& chmod g+ws "/usr/local/lib/R/site-library" 	&& ln -s /usr/lib/R/site-library/littler/examples/install.r /usr/local/bin/install.r 	&& ln -s /usr/lib/R/site-library/littler/examples/install2.r /usr/local/bin/install2.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installBioc.r /usr/local/bin/installBioc.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installDeps.r /usr/local/bin/installDeps.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installGithub.r /usr/local/bin/installGithub.r 	&& ln -s /usr/lib/R/site-library/littler/examples/testInstalled.r /usr/local/bin/testInstalled.r 	&& rm -rf /tmp/downloaded_packages/ /tmp/*.rds 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:37:12 GMT
CMD ["R"]
```

-	Layers:
	-	`sha256:eccb57d130b36345664d47d9d0d5fa29118c8cc540ed128f1d263204c6595d6f`  
		Last Modified: Sat, 19 Dec 2026 01:17:36 GMT  
		Size: 50.2 MB (50183603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11cce11299e78bc015036a99f54bbbf838d9c95725fa5de83ea2bf678f50767b`  
		Last Modified: Sat, 19 Dec 2026 02:37:55 GMT  
		Size: 3.3 KB (3310 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e4066f99c6ad9ed117bbc71d06d24793d5030698503133a5f64cdaba6e9f557`  
		Last Modified: Sat, 19 Dec 2026 02:37:55 GMT  
		Size: 27.1 MB (27101470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40aec94c00294b98dc4dad9aa1fd53a05df55ba2ea2b7f4247c931d9589259a4`  
		Last Modified: Sat, 19 Dec 2026 02:37:55 GMT  
		Size: 868.6 KB (868643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b43477a8616480bfdc22518a532d2f285dd5219428d8a72b010dfe904788502e`  
		Last Modified: Sat, 19 Dec 2026 02:37:55 GMT  
		Size: 420.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91ee57a60ac58b8d8418a22a681ed879aaf91f5ce287871fde715eb175a8e0bf`  
		Last Modified: Sat, 19 Dec 2026 02:38:02 GMT  
		Size: 304.3 MB (304347140 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `r-base:4.6.2` - unknown; unknown

```console
$ docker pull r-base@sha256:f57537b966754eb23ed370afaf15c09682b9a6587722eedf712c61e5acb5f7c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.4 MB (13353236 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d35b969b059c7d8597c010232421e73f70c3a313a59ea34a402d921bb375b93`

```dockerfile
```

-	Layers:
	-	`sha256:483624a565fbb4a2aa2323b11e6024a675a0349483cbcd045cda30f3c202a0b7`  
		Last Modified: Sat, 19 Dec 2026 02:37:55 GMT  
		Size: 13.3 MB (13333936 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9f45ef3fc125fd6347872e86066f1b8a6ab2d55ec61b1071f142739e426f5f1d`  
		Last Modified: Sat, 19 Dec 2026 02:37:55 GMT  
		Size: 19.3 KB (19300 bytes)  
		MIME: application/vnd.in-toto+json

### `r-base:4.6.2` - linux; ppc64le

```console
$ docker pull r-base@sha256:11d0c460d6f6526cb88d5b37cdd32b5080354921769b593de0995fd223db73da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **395.5 MB (395491355 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30a33d6a7455a6a550b42b5a8253e6f910d7703310f5330e8599448c36c2736b`
-	Default Command: `["R"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'testing' '@1797552000'
# Sat, 19 Dec 2026 04:34:09 GMT
LABEL org.opencontainers.image.licenses=GPL-2.0-or-later org.opencontainers.image.source=https://github.com/rocker-org/rocker org.opencontainers.image.vendor=Rocker Project org.opencontainers.image.authors=Dirk Eddelbuettel <edd@debian.org>
# Sat, 19 Dec 2026 04:34:09 GMT
RUN useradd -s /bin/bash -m docker 	&& usermod -a -G staff docker # buildkit
# Sat, 19 Dec 2026 04:34:27 GMT
RUN apt-get update 	&& apt-get install -y --no-install-recommends 		ed 		less 		locales 		vim-tiny 		wget 		ca-certificates 		fonts-texgyre 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:34:30 GMT
RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen 	&& locale-gen en_US.utf8 	&& /usr/sbin/update-locale LANG=en_US.UTF-8 # buildkit
# Sat, 19 Dec 2026 04:34:30 GMT
ENV LC_ALL=en_US.UTF-8
# Sat, 19 Dec 2026 04:34:30 GMT
ENV LANG=en_US.UTF-8
# Sat, 19 Dec 2026 04:34:30 GMT
RUN echo "Types: deb" > /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "URIs: http://deb.debian.org/debian/" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Suites: sid" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Components: main" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg" >> /etc/apt/sources.list.d/debian-unstable.sources         && echo 'APT::Default-Release "testing";' > /etc/apt/apt.conf.d/default         && echo 'APT::Install-Recommends "false";' > /etc/apt/apt.conf.d/90local-no-recommends # buildkit
# Sat, 19 Dec 2026 04:34:30 GMT
ENV R_BASE_VERSION=4.6.2
# Sat, 19 Dec 2026 04:36:57 GMT
RUN apt-get update         && apt-get install -y -t unstable --no-install-recommends                 libopenblas0-pthread 		littler                 r-cran-docopt                 r-cran-littler 		r-base=${R_BASE_VERSION}-* 		r-base-dev=${R_BASE_VERSION}-*                 r-base-core=${R_BASE_VERSION}-* 		r-recommended=${R_BASE_VERSION}-* 	&& chown root:staff "/usr/local/lib/R/site-library" 	&& chmod g+ws "/usr/local/lib/R/site-library" 	&& ln -s /usr/lib/R/site-library/littler/examples/install.r /usr/local/bin/install.r 	&& ln -s /usr/lib/R/site-library/littler/examples/install2.r /usr/local/bin/install2.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installBioc.r /usr/local/bin/installBioc.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installDeps.r /usr/local/bin/installDeps.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installGithub.r /usr/local/bin/installGithub.r 	&& ln -s /usr/lib/R/site-library/littler/examples/testInstalled.r /usr/local/bin/testInstalled.r 	&& rm -rf /tmp/downloaded_packages/ /tmp/*.rds 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:36:57 GMT
CMD ["R"]
```

-	Layers:
	-	`sha256:e0eccda9cf5d840a8fd9f0df0cd2582f2cd7abc1b5a574cb95d63a4d459fa3bb`  
		Last Modified: Sat, 19 Dec 2026 01:17:55 GMT  
		Size: 55.7 MB (55659700 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16c5790e7be776af70bfc7194a30e50c5310261eec6972fc764abdddeea01b49`  
		Last Modified: Sat, 19 Dec 2026 04:38:28 GMT  
		Size: 3.3 KB (3312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26dfbcf8dce73c26859a6ca4fcf499555d3f50f059aead95a3e1edbd75697633`  
		Last Modified: Sat, 19 Dec 2026 04:38:29 GMT  
		Size: 27.6 MB (27570674 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:737af726f755f439e997bcd39567c9118108980099189742173007bebef59bcf`  
		Last Modified: Sat, 19 Dec 2026 04:38:28 GMT  
		Size: 868.7 KB (868667 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d38a0146a957b7ef9bcd00db6498229f7e041968d79e0f327fa5f033cef85f69`  
		Last Modified: Sat, 19 Dec 2026 04:38:28 GMT  
		Size: 421.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8517a88b42533223266b6c31807c074fd619d8521d928252ccda2a2ef345522`  
		Last Modified: Sat, 19 Dec 2026 04:38:36 GMT  
		Size: 311.4 MB (311388581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `r-base:4.6.2` - unknown; unknown

```console
$ docker pull r-base@sha256:28998eaafa88ffc5c1868615270d74d397a8552a85c650726177e7dd36fa432b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.2 MB (13244831 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:207862553f828e867c5dd74eb1c72b177e44c2957b1d24e952c8a7abebf52d36`

```dockerfile
```

-	Layers:
	-	`sha256:1c92e98a551e897459fda2761c6973357cdf31c2ab7bc18ce9e35141a19f660c`  
		Last Modified: Sat, 19 Dec 2026 04:38:29 GMT  
		Size: 13.2 MB (13225633 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3f9050b5d2c4348a54d139134f9ddcf2f10f2e3064dc47e6ad96595e2a113b74`  
		Last Modified: Sat, 19 Dec 2026 04:38:28 GMT  
		Size: 19.2 KB (19198 bytes)  
		MIME: application/vnd.in-toto+json

### `r-base:4.6.2` - linux; s390x

```console
$ docker pull r-base@sha256:4bddd8fbfcd4623673dd74ffce11313f4983fe31ab0d549144b3f8f53623aa06
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **365.7 MB (365669114 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2f6d3ce0fb137184e87b51f5a991b1abd080e8bf904fcc41831f85769b637b7`
-	Default Command: `["R"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'testing' '@1797552000'
# Sat, 19 Dec 2026 03:14:29 GMT
LABEL org.opencontainers.image.licenses=GPL-2.0-or-later org.opencontainers.image.source=https://github.com/rocker-org/rocker org.opencontainers.image.vendor=Rocker Project org.opencontainers.image.authors=Dirk Eddelbuettel <edd@debian.org>
# Sat, 19 Dec 2026 03:14:29 GMT
RUN useradd -s /bin/bash -m docker 	&& usermod -a -G staff docker # buildkit
# Sat, 19 Dec 2026 03:14:41 GMT
RUN apt-get update 	&& apt-get install -y --no-install-recommends 		ed 		less 		locales 		vim-tiny 		wget 		ca-certificates 		fonts-texgyre 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:14:42 GMT
RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen 	&& locale-gen en_US.utf8 	&& /usr/sbin/update-locale LANG=en_US.UTF-8 # buildkit
# Sat, 19 Dec 2026 03:14:42 GMT
ENV LC_ALL=en_US.UTF-8
# Sat, 19 Dec 2026 03:14:42 GMT
ENV LANG=en_US.UTF-8
# Sat, 19 Dec 2026 03:14:42 GMT
RUN echo "Types: deb" > /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "URIs: http://deb.debian.org/debian/" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Suites: sid" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Components: main" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg" >> /etc/apt/sources.list.d/debian-unstable.sources         && echo 'APT::Default-Release "testing";' > /etc/apt/apt.conf.d/default         && echo 'APT::Install-Recommends "false";' > /etc/apt/apt.conf.d/90local-no-recommends # buildkit
# Sat, 19 Dec 2026 03:14:42 GMT
ENV R_BASE_VERSION=4.6.2
# Sat, 19 Dec 2026 03:16:01 GMT
RUN apt-get update         && apt-get install -y -t unstable --no-install-recommends                 libopenblas0-pthread 		littler                 r-cran-docopt                 r-cran-littler 		r-base=${R_BASE_VERSION}-* 		r-base-dev=${R_BASE_VERSION}-*                 r-base-core=${R_BASE_VERSION}-* 		r-recommended=${R_BASE_VERSION}-* 	&& chown root:staff "/usr/local/lib/R/site-library" 	&& chmod g+ws "/usr/local/lib/R/site-library" 	&& ln -s /usr/lib/R/site-library/littler/examples/install.r /usr/local/bin/install.r 	&& ln -s /usr/lib/R/site-library/littler/examples/install2.r /usr/local/bin/install2.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installBioc.r /usr/local/bin/installBioc.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installDeps.r /usr/local/bin/installDeps.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installGithub.r /usr/local/bin/installGithub.r 	&& ln -s /usr/lib/R/site-library/littler/examples/testInstalled.r /usr/local/bin/testInstalled.r 	&& rm -rf /tmp/downloaded_packages/ /tmp/*.rds 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:16:01 GMT
CMD ["R"]
```

-	Layers:
	-	`sha256:747d5be95c340f8241b2c9adbe41abf54cf359c6bf644847527f7f33c80f5205`  
		Last Modified: Sat, 19 Dec 2026 01:16:03 GMT  
		Size: 50.1 MB (50094844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:479656673f605b245b89f7a640d1c341df7eaebd9f797abaa100d74038a172ac`  
		Last Modified: Sat, 19 Dec 2026 03:17:06 GMT  
		Size: 3.3 KB (3315 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3208e4eedd66f9c5e34ba7419eb50453e6cba156fcf6c248566610fb53121cc9`  
		Last Modified: Sat, 19 Dec 2026 03:17:06 GMT  
		Size: 27.2 MB (27210841 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c62a52d298724d5e744501817113a1a115f31ffac3ae15e89907b035e4831711`  
		Last Modified: Sat, 19 Dec 2026 03:17:05 GMT  
		Size: 924.7 KB (924713 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a002b32f86dfffa2b18e6ae7d3e4cd7b2fcb36ed59f13732927fa131b226815`  
		Last Modified: Sat, 19 Dec 2026 03:17:06 GMT  
		Size: 421.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98e539ef6192f693a35949a95363c333eedd7048646806a69f2d5e577256f15b`  
		Last Modified: Sat, 19 Dec 2026 03:17:11 GMT  
		Size: 287.4 MB (287434980 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `r-base:4.6.2` - unknown; unknown

```console
$ docker pull r-base@sha256:fc1f89d5fe6a2830ce4bf38ba080d4e31f8c99ce630b7f8120e66a4bc2896690
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13057299 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1332cb34cb88a1e1ffa301a289ff2a84c83713fe7f9285f4001d4d20eee435b1`

```dockerfile
```

-	Layers:
	-	`sha256:68c436b9c5c9f07c9d6285409a9b623b83685efcff2b5702de4abd9fe4b7c586`  
		Last Modified: Sat, 19 Dec 2026 03:17:06 GMT  
		Size: 13.0 MB (13038139 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c036190ac5c5478518fb15536310d36b350df14bfe572632a9cee7875c2bb978`  
		Last Modified: Sat, 19 Dec 2026 03:17:05 GMT  
		Size: 19.2 KB (19160 bytes)  
		MIME: application/vnd.in-toto+json

## `r-base:latest`

```console
$ docker pull r-base@sha256:f5160a355151f6970a71a8c21a86fce16ad01330b95e64a7b1e60b5c0f44560f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `r-base:latest` - linux; amd64

```console
$ docker pull r-base@sha256:dc1feb021b58ae3b0cc00f0f6f8ff9f3403a56c80a9e3e6955a78ced50ad40eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **404.9 MB (404936410 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66adb70a896137955519308a910210c44a7211ea372216f5794cfc95a7f3a7b9`
-	Default Command: `["R"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'testing' '@1797552000'
# Sat, 19 Dec 2026 02:32:08 GMT
LABEL org.opencontainers.image.licenses=GPL-2.0-or-later org.opencontainers.image.source=https://github.com/rocker-org/rocker org.opencontainers.image.vendor=Rocker Project org.opencontainers.image.authors=Dirk Eddelbuettel <edd@debian.org>
# Sat, 19 Dec 2026 02:32:08 GMT
RUN useradd -s /bin/bash -m docker 	&& usermod -a -G staff docker # buildkit
# Sat, 19 Dec 2026 02:32:15 GMT
RUN apt-get update 	&& apt-get install -y --no-install-recommends 		ed 		less 		locales 		vim-tiny 		wget 		ca-certificates 		fonts-texgyre 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:32:16 GMT
RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen 	&& locale-gen en_US.utf8 	&& /usr/sbin/update-locale LANG=en_US.UTF-8 # buildkit
# Sat, 19 Dec 2026 02:32:16 GMT
ENV LC_ALL=en_US.UTF-8
# Sat, 19 Dec 2026 02:32:16 GMT
ENV LANG=en_US.UTF-8
# Sat, 19 Dec 2026 02:32:16 GMT
RUN echo "Types: deb" > /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "URIs: http://deb.debian.org/debian/" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Suites: sid" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Components: main" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg" >> /etc/apt/sources.list.d/debian-unstable.sources         && echo 'APT::Default-Release "testing";' > /etc/apt/apt.conf.d/default         && echo 'APT::Install-Recommends "false";' > /etc/apt/apt.conf.d/90local-no-recommends # buildkit
# Sat, 19 Dec 2026 02:32:16 GMT
ENV R_BASE_VERSION=4.6.2
# Sat, 19 Dec 2026 02:33:08 GMT
RUN apt-get update         && apt-get install -y -t unstable --no-install-recommends                 libopenblas0-pthread 		littler                 r-cran-docopt                 r-cran-littler 		r-base=${R_BASE_VERSION}-* 		r-base-dev=${R_BASE_VERSION}-*                 r-base-core=${R_BASE_VERSION}-* 		r-recommended=${R_BASE_VERSION}-* 	&& chown root:staff "/usr/local/lib/R/site-library" 	&& chmod g+ws "/usr/local/lib/R/site-library" 	&& ln -s /usr/lib/R/site-library/littler/examples/install.r /usr/local/bin/install.r 	&& ln -s /usr/lib/R/site-library/littler/examples/install2.r /usr/local/bin/install2.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installBioc.r /usr/local/bin/installBioc.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installDeps.r /usr/local/bin/installDeps.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installGithub.r /usr/local/bin/installGithub.r 	&& ln -s /usr/lib/R/site-library/littler/examples/testInstalled.r /usr/local/bin/testInstalled.r 	&& rm -rf /tmp/downloaded_packages/ /tmp/*.rds 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:33:08 GMT
CMD ["R"]
```

-	Layers:
	-	`sha256:55b9d059d5f22708d7c975d3968ba2b8ee6d7b556301c59032c3f7c95bd8c09b`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 51.1 MB (51091888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae736a87c0eacba25979b82520ea7fd2969545f0ed81ecadc6ff9eff30557508`  
		Last Modified: Sat, 19 Dec 2026 02:33:50 GMT  
		Size: 3.3 KB (3312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3deacaa8df84a756062d6537383561b0d1def9798c738afeae4aa8684b133cf9`  
		Last Modified: Sat, 19 Dec 2026 02:33:50 GMT  
		Size: 27.4 MB (27405910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bb1a0e97e5dbf19521f73b71b4b71634440d0832b512359ff84cffee3df145e`  
		Last Modified: Sat, 19 Dec 2026 02:33:50 GMT  
		Size: 868.7 KB (868666 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2683e298a7b4372237c0672cc5ae14c4a5b2efba919b65fc871a69e4de75a1ed`  
		Last Modified: Sat, 19 Dec 2026 02:33:50 GMT  
		Size: 421.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:149fba435da736c528fbad8ab1ad1a10a01c6d62f6bdd2581c261c617492382d`  
		Last Modified: Sat, 19 Dec 2026 02:33:56 GMT  
		Size: 325.6 MB (325566213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `r-base:latest` - unknown; unknown

```console
$ docker pull r-base@sha256:2933bbfcbbe1cce684ed009292d9ca9ae1a991bf0d26579bfca0423953242a7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.2 MB (13234335 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf65fd66afc254a8dab8f4e24bd3e06dba43ee233fe765d851839630bfa2779a`

```dockerfile
```

-	Layers:
	-	`sha256:782f076bbde3970529149b1b90f865f8f2703f45096989a00448e0e79ec3ad48`  
		Last Modified: Sat, 19 Dec 2026 02:33:50 GMT  
		Size: 13.2 MB (13215175 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a00469315327764e2ceff344725f300ef9065c17e1763359eb93f9e3d92360b7`  
		Last Modified: Sat, 19 Dec 2026 02:33:50 GMT  
		Size: 19.2 KB (19160 bytes)  
		MIME: application/vnd.in-toto+json

### `r-base:latest` - linux; arm64 variant v8

```console
$ docker pull r-base@sha256:58df8bf0e4701345e2d2dfdf9bf60b40bfb2b95a804d24b6974c4ae5beffe2ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **382.5 MB (382504586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab55e8eb95859c0e38a9bf361d3f0a6d3f022625753b24879d16a35e72b3778c`
-	Default Command: `["R"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'testing' '@1797552000'
# Sat, 19 Dec 2026 02:36:01 GMT
LABEL org.opencontainers.image.licenses=GPL-2.0-or-later org.opencontainers.image.source=https://github.com/rocker-org/rocker org.opencontainers.image.vendor=Rocker Project org.opencontainers.image.authors=Dirk Eddelbuettel <edd@debian.org>
# Sat, 19 Dec 2026 02:36:01 GMT
RUN useradd -s /bin/bash -m docker 	&& usermod -a -G staff docker # buildkit
# Sat, 19 Dec 2026 02:36:08 GMT
RUN apt-get update 	&& apt-get install -y --no-install-recommends 		ed 		less 		locales 		vim-tiny 		wget 		ca-certificates 		fonts-texgyre 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:36:10 GMT
RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen 	&& locale-gen en_US.utf8 	&& /usr/sbin/update-locale LANG=en_US.UTF-8 # buildkit
# Sat, 19 Dec 2026 02:36:10 GMT
ENV LC_ALL=en_US.UTF-8
# Sat, 19 Dec 2026 02:36:10 GMT
ENV LANG=en_US.UTF-8
# Sat, 19 Dec 2026 02:36:10 GMT
RUN echo "Types: deb" > /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "URIs: http://deb.debian.org/debian/" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Suites: sid" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Components: main" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg" >> /etc/apt/sources.list.d/debian-unstable.sources         && echo 'APT::Default-Release "testing";' > /etc/apt/apt.conf.d/default         && echo 'APT::Install-Recommends "false";' > /etc/apt/apt.conf.d/90local-no-recommends # buildkit
# Sat, 19 Dec 2026 02:36:10 GMT
ENV R_BASE_VERSION=4.6.2
# Sat, 19 Dec 2026 02:37:12 GMT
RUN apt-get update         && apt-get install -y -t unstable --no-install-recommends                 libopenblas0-pthread 		littler                 r-cran-docopt                 r-cran-littler 		r-base=${R_BASE_VERSION}-* 		r-base-dev=${R_BASE_VERSION}-*                 r-base-core=${R_BASE_VERSION}-* 		r-recommended=${R_BASE_VERSION}-* 	&& chown root:staff "/usr/local/lib/R/site-library" 	&& chmod g+ws "/usr/local/lib/R/site-library" 	&& ln -s /usr/lib/R/site-library/littler/examples/install.r /usr/local/bin/install.r 	&& ln -s /usr/lib/R/site-library/littler/examples/install2.r /usr/local/bin/install2.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installBioc.r /usr/local/bin/installBioc.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installDeps.r /usr/local/bin/installDeps.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installGithub.r /usr/local/bin/installGithub.r 	&& ln -s /usr/lib/R/site-library/littler/examples/testInstalled.r /usr/local/bin/testInstalled.r 	&& rm -rf /tmp/downloaded_packages/ /tmp/*.rds 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:37:12 GMT
CMD ["R"]
```

-	Layers:
	-	`sha256:eccb57d130b36345664d47d9d0d5fa29118c8cc540ed128f1d263204c6595d6f`  
		Last Modified: Sat, 19 Dec 2026 01:17:36 GMT  
		Size: 50.2 MB (50183603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11cce11299e78bc015036a99f54bbbf838d9c95725fa5de83ea2bf678f50767b`  
		Last Modified: Sat, 19 Dec 2026 02:37:55 GMT  
		Size: 3.3 KB (3310 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e4066f99c6ad9ed117bbc71d06d24793d5030698503133a5f64cdaba6e9f557`  
		Last Modified: Sat, 19 Dec 2026 02:37:55 GMT  
		Size: 27.1 MB (27101470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40aec94c00294b98dc4dad9aa1fd53a05df55ba2ea2b7f4247c931d9589259a4`  
		Last Modified: Sat, 19 Dec 2026 02:37:55 GMT  
		Size: 868.6 KB (868643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b43477a8616480bfdc22518a532d2f285dd5219428d8a72b010dfe904788502e`  
		Last Modified: Sat, 19 Dec 2026 02:37:55 GMT  
		Size: 420.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91ee57a60ac58b8d8418a22a681ed879aaf91f5ce287871fde715eb175a8e0bf`  
		Last Modified: Sat, 19 Dec 2026 02:38:02 GMT  
		Size: 304.3 MB (304347140 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `r-base:latest` - unknown; unknown

```console
$ docker pull r-base@sha256:f57537b966754eb23ed370afaf15c09682b9a6587722eedf712c61e5acb5f7c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.4 MB (13353236 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d35b969b059c7d8597c010232421e73f70c3a313a59ea34a402d921bb375b93`

```dockerfile
```

-	Layers:
	-	`sha256:483624a565fbb4a2aa2323b11e6024a675a0349483cbcd045cda30f3c202a0b7`  
		Last Modified: Sat, 19 Dec 2026 02:37:55 GMT  
		Size: 13.3 MB (13333936 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9f45ef3fc125fd6347872e86066f1b8a6ab2d55ec61b1071f142739e426f5f1d`  
		Last Modified: Sat, 19 Dec 2026 02:37:55 GMT  
		Size: 19.3 KB (19300 bytes)  
		MIME: application/vnd.in-toto+json

### `r-base:latest` - linux; ppc64le

```console
$ docker pull r-base@sha256:11d0c460d6f6526cb88d5b37cdd32b5080354921769b593de0995fd223db73da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **395.5 MB (395491355 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30a33d6a7455a6a550b42b5a8253e6f910d7703310f5330e8599448c36c2736b`
-	Default Command: `["R"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'testing' '@1797552000'
# Sat, 19 Dec 2026 04:34:09 GMT
LABEL org.opencontainers.image.licenses=GPL-2.0-or-later org.opencontainers.image.source=https://github.com/rocker-org/rocker org.opencontainers.image.vendor=Rocker Project org.opencontainers.image.authors=Dirk Eddelbuettel <edd@debian.org>
# Sat, 19 Dec 2026 04:34:09 GMT
RUN useradd -s /bin/bash -m docker 	&& usermod -a -G staff docker # buildkit
# Sat, 19 Dec 2026 04:34:27 GMT
RUN apt-get update 	&& apt-get install -y --no-install-recommends 		ed 		less 		locales 		vim-tiny 		wget 		ca-certificates 		fonts-texgyre 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:34:30 GMT
RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen 	&& locale-gen en_US.utf8 	&& /usr/sbin/update-locale LANG=en_US.UTF-8 # buildkit
# Sat, 19 Dec 2026 04:34:30 GMT
ENV LC_ALL=en_US.UTF-8
# Sat, 19 Dec 2026 04:34:30 GMT
ENV LANG=en_US.UTF-8
# Sat, 19 Dec 2026 04:34:30 GMT
RUN echo "Types: deb" > /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "URIs: http://deb.debian.org/debian/" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Suites: sid" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Components: main" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg" >> /etc/apt/sources.list.d/debian-unstable.sources         && echo 'APT::Default-Release "testing";' > /etc/apt/apt.conf.d/default         && echo 'APT::Install-Recommends "false";' > /etc/apt/apt.conf.d/90local-no-recommends # buildkit
# Sat, 19 Dec 2026 04:34:30 GMT
ENV R_BASE_VERSION=4.6.2
# Sat, 19 Dec 2026 04:36:57 GMT
RUN apt-get update         && apt-get install -y -t unstable --no-install-recommends                 libopenblas0-pthread 		littler                 r-cran-docopt                 r-cran-littler 		r-base=${R_BASE_VERSION}-* 		r-base-dev=${R_BASE_VERSION}-*                 r-base-core=${R_BASE_VERSION}-* 		r-recommended=${R_BASE_VERSION}-* 	&& chown root:staff "/usr/local/lib/R/site-library" 	&& chmod g+ws "/usr/local/lib/R/site-library" 	&& ln -s /usr/lib/R/site-library/littler/examples/install.r /usr/local/bin/install.r 	&& ln -s /usr/lib/R/site-library/littler/examples/install2.r /usr/local/bin/install2.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installBioc.r /usr/local/bin/installBioc.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installDeps.r /usr/local/bin/installDeps.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installGithub.r /usr/local/bin/installGithub.r 	&& ln -s /usr/lib/R/site-library/littler/examples/testInstalled.r /usr/local/bin/testInstalled.r 	&& rm -rf /tmp/downloaded_packages/ /tmp/*.rds 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:36:57 GMT
CMD ["R"]
```

-	Layers:
	-	`sha256:e0eccda9cf5d840a8fd9f0df0cd2582f2cd7abc1b5a574cb95d63a4d459fa3bb`  
		Last Modified: Sat, 19 Dec 2026 01:17:55 GMT  
		Size: 55.7 MB (55659700 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16c5790e7be776af70bfc7194a30e50c5310261eec6972fc764abdddeea01b49`  
		Last Modified: Sat, 19 Dec 2026 04:38:28 GMT  
		Size: 3.3 KB (3312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26dfbcf8dce73c26859a6ca4fcf499555d3f50f059aead95a3e1edbd75697633`  
		Last Modified: Sat, 19 Dec 2026 04:38:29 GMT  
		Size: 27.6 MB (27570674 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:737af726f755f439e997bcd39567c9118108980099189742173007bebef59bcf`  
		Last Modified: Sat, 19 Dec 2026 04:38:28 GMT  
		Size: 868.7 KB (868667 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d38a0146a957b7ef9bcd00db6498229f7e041968d79e0f327fa5f033cef85f69`  
		Last Modified: Sat, 19 Dec 2026 04:38:28 GMT  
		Size: 421.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8517a88b42533223266b6c31807c074fd619d8521d928252ccda2a2ef345522`  
		Last Modified: Sat, 19 Dec 2026 04:38:36 GMT  
		Size: 311.4 MB (311388581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `r-base:latest` - unknown; unknown

```console
$ docker pull r-base@sha256:28998eaafa88ffc5c1868615270d74d397a8552a85c650726177e7dd36fa432b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.2 MB (13244831 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:207862553f828e867c5dd74eb1c72b177e44c2957b1d24e952c8a7abebf52d36`

```dockerfile
```

-	Layers:
	-	`sha256:1c92e98a551e897459fda2761c6973357cdf31c2ab7bc18ce9e35141a19f660c`  
		Last Modified: Sat, 19 Dec 2026 04:38:29 GMT  
		Size: 13.2 MB (13225633 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3f9050b5d2c4348a54d139134f9ddcf2f10f2e3064dc47e6ad96595e2a113b74`  
		Last Modified: Sat, 19 Dec 2026 04:38:28 GMT  
		Size: 19.2 KB (19198 bytes)  
		MIME: application/vnd.in-toto+json

### `r-base:latest` - linux; s390x

```console
$ docker pull r-base@sha256:4bddd8fbfcd4623673dd74ffce11313f4983fe31ab0d549144b3f8f53623aa06
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **365.7 MB (365669114 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2f6d3ce0fb137184e87b51f5a991b1abd080e8bf904fcc41831f85769b637b7`
-	Default Command: `["R"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'testing' '@1797552000'
# Sat, 19 Dec 2026 03:14:29 GMT
LABEL org.opencontainers.image.licenses=GPL-2.0-or-later org.opencontainers.image.source=https://github.com/rocker-org/rocker org.opencontainers.image.vendor=Rocker Project org.opencontainers.image.authors=Dirk Eddelbuettel <edd@debian.org>
# Sat, 19 Dec 2026 03:14:29 GMT
RUN useradd -s /bin/bash -m docker 	&& usermod -a -G staff docker # buildkit
# Sat, 19 Dec 2026 03:14:41 GMT
RUN apt-get update 	&& apt-get install -y --no-install-recommends 		ed 		less 		locales 		vim-tiny 		wget 		ca-certificates 		fonts-texgyre 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:14:42 GMT
RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen 	&& locale-gen en_US.utf8 	&& /usr/sbin/update-locale LANG=en_US.UTF-8 # buildkit
# Sat, 19 Dec 2026 03:14:42 GMT
ENV LC_ALL=en_US.UTF-8
# Sat, 19 Dec 2026 03:14:42 GMT
ENV LANG=en_US.UTF-8
# Sat, 19 Dec 2026 03:14:42 GMT
RUN echo "Types: deb" > /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "URIs: http://deb.debian.org/debian/" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Suites: sid" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Components: main" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg" >> /etc/apt/sources.list.d/debian-unstable.sources         && echo 'APT::Default-Release "testing";' > /etc/apt/apt.conf.d/default         && echo 'APT::Install-Recommends "false";' > /etc/apt/apt.conf.d/90local-no-recommends # buildkit
# Sat, 19 Dec 2026 03:14:42 GMT
ENV R_BASE_VERSION=4.6.2
# Sat, 19 Dec 2026 03:16:01 GMT
RUN apt-get update         && apt-get install -y -t unstable --no-install-recommends                 libopenblas0-pthread 		littler                 r-cran-docopt                 r-cran-littler 		r-base=${R_BASE_VERSION}-* 		r-base-dev=${R_BASE_VERSION}-*                 r-base-core=${R_BASE_VERSION}-* 		r-recommended=${R_BASE_VERSION}-* 	&& chown root:staff "/usr/local/lib/R/site-library" 	&& chmod g+ws "/usr/local/lib/R/site-library" 	&& ln -s /usr/lib/R/site-library/littler/examples/install.r /usr/local/bin/install.r 	&& ln -s /usr/lib/R/site-library/littler/examples/install2.r /usr/local/bin/install2.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installBioc.r /usr/local/bin/installBioc.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installDeps.r /usr/local/bin/installDeps.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installGithub.r /usr/local/bin/installGithub.r 	&& ln -s /usr/lib/R/site-library/littler/examples/testInstalled.r /usr/local/bin/testInstalled.r 	&& rm -rf /tmp/downloaded_packages/ /tmp/*.rds 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:16:01 GMT
CMD ["R"]
```

-	Layers:
	-	`sha256:747d5be95c340f8241b2c9adbe41abf54cf359c6bf644847527f7f33c80f5205`  
		Last Modified: Sat, 19 Dec 2026 01:16:03 GMT  
		Size: 50.1 MB (50094844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:479656673f605b245b89f7a640d1c341df7eaebd9f797abaa100d74038a172ac`  
		Last Modified: Sat, 19 Dec 2026 03:17:06 GMT  
		Size: 3.3 KB (3315 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3208e4eedd66f9c5e34ba7419eb50453e6cba156fcf6c248566610fb53121cc9`  
		Last Modified: Sat, 19 Dec 2026 03:17:06 GMT  
		Size: 27.2 MB (27210841 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c62a52d298724d5e744501817113a1a115f31ffac3ae15e89907b035e4831711`  
		Last Modified: Sat, 19 Dec 2026 03:17:05 GMT  
		Size: 924.7 KB (924713 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a002b32f86dfffa2b18e6ae7d3e4cd7b2fcb36ed59f13732927fa131b226815`  
		Last Modified: Sat, 19 Dec 2026 03:17:06 GMT  
		Size: 421.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98e539ef6192f693a35949a95363c333eedd7048646806a69f2d5e577256f15b`  
		Last Modified: Sat, 19 Dec 2026 03:17:11 GMT  
		Size: 287.4 MB (287434980 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `r-base:latest` - unknown; unknown

```console
$ docker pull r-base@sha256:fc1f89d5fe6a2830ce4bf38ba080d4e31f8c99ce630b7f8120e66a4bc2896690
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13057299 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1332cb34cb88a1e1ffa301a289ff2a84c83713fe7f9285f4001d4d20eee435b1`

```dockerfile
```

-	Layers:
	-	`sha256:68c436b9c5c9f07c9d6285409a9b623b83685efcff2b5702de4abd9fe4b7c586`  
		Last Modified: Sat, 19 Dec 2026 03:17:06 GMT  
		Size: 13.0 MB (13038139 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c036190ac5c5478518fb15536310d36b350df14bfe572632a9cee7875c2bb978`  
		Last Modified: Sat, 19 Dec 2026 03:17:05 GMT  
		Size: 19.2 KB (19160 bytes)  
		MIME: application/vnd.in-toto+json
