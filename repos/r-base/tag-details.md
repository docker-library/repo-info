<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `r-base`

-	[`r-base:4.6.2`](#r-base462)
-	[`r-base:latest`](#r-baselatest)

## `r-base:4.6.2`

```console
$ docker pull r-base@sha256:e9dfd1e92f2c411dc387d1b4eb6503a2d77736361dcdae6eb0933c4c6d2c4fe2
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
$ docker pull r-base@sha256:de534ffcb31e4e819a5d7736038bb4b2a6d95cb7c0b4c3d0c7e8890c6c691898
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.6 MB (379592688 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a80007587c5ab711a4ab6b095f41e70a8f458908303bd89c22b8b75095a7bb22`
-	Default Command: `["R"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'testing' '@1795392000'
# Tue, 24 Nov 2026 06:35:37 GMT
LABEL org.opencontainers.image.licenses=GPL-2.0-or-later org.opencontainers.image.source=https://github.com/rocker-org/rocker org.opencontainers.image.vendor=Rocker Project org.opencontainers.image.authors=Dirk Eddelbuettel <edd@debian.org>
# Tue, 24 Nov 2026 06:35:37 GMT
RUN useradd -s /bin/bash -m docker 	&& usermod -a -G staff docker # buildkit
# Tue, 24 Nov 2026 06:36:04 GMT
RUN apt-get update 	&& apt-get install -y --no-install-recommends 		ed 		less 		locales 		vim-tiny 		wget 		ca-certificates 		fonts-texgyre 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 06:36:07 GMT
RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen 	&& locale-gen en_US.utf8 	&& /usr/sbin/update-locale LANG=en_US.UTF-8 # buildkit
# Tue, 24 Nov 2026 06:36:07 GMT
ENV LC_ALL=en_US.UTF-8
# Tue, 24 Nov 2026 06:36:07 GMT
ENV LANG=en_US.UTF-8
# Tue, 24 Nov 2026 06:36:07 GMT
RUN echo "Types: deb" > /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "URIs: http://deb.debian.org/debian/" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Suites: sid" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Components: main" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg" >> /etc/apt/sources.list.d/debian-unstable.sources         && echo 'APT::Default-Release "testing";' > /etc/apt/apt.conf.d/default         && echo 'APT::Install-Recommends "false";' > /etc/apt/apt.conf.d/90local-no-recommends # buildkit
# Tue, 24 Nov 2026 06:36:07 GMT
ENV R_BASE_VERSION=4.6.2
# Tue, 24 Nov 2026 06:38:04 GMT
RUN apt-get update         && apt-get install -y -t unstable --no-install-recommends                 libopenblas0-pthread 		littler                 r-cran-docopt                 r-cran-littler 		r-base=${R_BASE_VERSION}-* 		r-base-dev=${R_BASE_VERSION}-*                 r-base-core=${R_BASE_VERSION}-* 		r-recommended=${R_BASE_VERSION}-* 	&& chown root:staff "/usr/local/lib/R/site-library" 	&& chmod g+ws "/usr/local/lib/R/site-library" 	&& ln -s /usr/lib/R/site-library/littler/examples/install.r /usr/local/bin/install.r 	&& ln -s /usr/lib/R/site-library/littler/examples/install2.r /usr/local/bin/install2.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installBioc.r /usr/local/bin/installBioc.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installDeps.r /usr/local/bin/installDeps.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installGithub.r /usr/local/bin/installGithub.r 	&& ln -s /usr/lib/R/site-library/littler/examples/testInstalled.r /usr/local/bin/testInstalled.r 	&& rm -rf /tmp/downloaded_packages/ /tmp/*.rds 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 06:38:04 GMT
CMD ["R"]
```

-	Layers:
	-	`sha256:41fc97a0dfedf7e7f772faaf975303a5634001f6f86dc376b2fedd8ee24a8b32`  
		Last Modified: Tue, 24 Nov 2026 03:42:14 GMT  
		Size: 55.4 MB (55430737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3da286c1993d2e519cd86ae1d545563edf223dfd5a5b1ef22e6344de2458b1f`  
		Last Modified: Tue, 24 Nov 2026 06:39:28 GMT  
		Size: 3.3 KB (3311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f11b643368ba9ca5f94aa51a9b0a6786dd226b88613fb2ad2e1acf78a6fefc3`  
		Last Modified: Tue, 24 Nov 2026 06:39:30 GMT  
		Size: 27.6 MB (27551078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c7698309f12a2c534d7db49f856348daef861f4eec285e26ac4f4539b5a9e3a`  
		Last Modified: Tue, 24 Nov 2026 06:39:28 GMT  
		Size: 868.6 KB (868647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9385e576e2485091f77e1b0777fdd24639f0510d4deadab2cc86365200d52b0d`  
		Last Modified: Tue, 24 Nov 2026 06:39:29 GMT  
		Size: 419.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:399483bf73822906c23171622129681146a1df4c06fafd2e29572aa5ef1454a6`  
		Last Modified: Tue, 24 Nov 2026 06:39:36 GMT  
		Size: 295.7 MB (295738496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `r-base:4.6.2` - unknown; unknown

```console
$ docker pull r-base@sha256:3206a014e916aa6db5092ab1d62eb7e31948f7b02a45589c817fe3d67d2a07f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13096015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2cfc9ce2ea183609b3cd72911771c8220ef7c8568397be389bd5de28d3fad66`

```dockerfile
```

-	Layers:
	-	`sha256:4fd798707fede24eaa7781321e5d5f125ba157ab5a99a19e4c7319d526b97e4d`  
		Last Modified: Tue, 24 Nov 2026 06:39:29 GMT  
		Size: 13.1 MB (13076815 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:63715f8696ea3f1f63d531fbcd6024333e9b014808d0499cf10fb7fbd77b155d`  
		Last Modified: Tue, 24 Nov 2026 06:39:28 GMT  
		Size: 19.2 KB (19200 bytes)  
		MIME: application/vnd.in-toto+json

### `r-base:4.6.2` - linux; s390x

```console
$ docker pull r-base@sha256:ee34bd43c2260d2dc6f1870faae01a09d39f9745a1dff63aae7c5f812d3f956d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **351.3 MB (351310944 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7091b6defdc2481ee33eb4ac7218f90fc983a8881a7e9609bde7b1ba19671094`
-	Default Command: `["R"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'testing' '@1795392000'
# Tue, 24 Nov 2026 04:48:37 GMT
LABEL org.opencontainers.image.licenses=GPL-2.0-or-later org.opencontainers.image.source=https://github.com/rocker-org/rocker org.opencontainers.image.vendor=Rocker Project org.opencontainers.image.authors=Dirk Eddelbuettel <edd@debian.org>
# Tue, 24 Nov 2026 04:48:37 GMT
RUN useradd -s /bin/bash -m docker 	&& usermod -a -G staff docker # buildkit
# Tue, 24 Nov 2026 04:48:45 GMT
RUN apt-get update 	&& apt-get install -y --no-install-recommends 		ed 		less 		locales 		vim-tiny 		wget 		ca-certificates 		fonts-texgyre 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:48:46 GMT
RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen 	&& locale-gen en_US.utf8 	&& /usr/sbin/update-locale LANG=en_US.UTF-8 # buildkit
# Tue, 24 Nov 2026 04:48:46 GMT
ENV LC_ALL=en_US.UTF-8
# Tue, 24 Nov 2026 04:48:46 GMT
ENV LANG=en_US.UTF-8
# Tue, 24 Nov 2026 04:48:46 GMT
RUN echo "Types: deb" > /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "URIs: http://deb.debian.org/debian/" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Suites: sid" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Components: main" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg" >> /etc/apt/sources.list.d/debian-unstable.sources         && echo 'APT::Default-Release "testing";' > /etc/apt/apt.conf.d/default         && echo 'APT::Install-Recommends "false";' > /etc/apt/apt.conf.d/90local-no-recommends # buildkit
# Tue, 24 Nov 2026 04:48:46 GMT
ENV R_BASE_VERSION=4.6.2
# Tue, 24 Nov 2026 04:49:35 GMT
RUN apt-get update         && apt-get install -y -t unstable --no-install-recommends                 libopenblas0-pthread 		littler                 r-cran-docopt                 r-cran-littler 		r-base=${R_BASE_VERSION}-* 		r-base-dev=${R_BASE_VERSION}-*                 r-base-core=${R_BASE_VERSION}-* 		r-recommended=${R_BASE_VERSION}-* 	&& chown root:staff "/usr/local/lib/R/site-library" 	&& chmod g+ws "/usr/local/lib/R/site-library" 	&& ln -s /usr/lib/R/site-library/littler/examples/install.r /usr/local/bin/install.r 	&& ln -s /usr/lib/R/site-library/littler/examples/install2.r /usr/local/bin/install2.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installBioc.r /usr/local/bin/installBioc.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installDeps.r /usr/local/bin/installDeps.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installGithub.r /usr/local/bin/installGithub.r 	&& ln -s /usr/lib/R/site-library/littler/examples/testInstalled.r /usr/local/bin/testInstalled.r 	&& rm -rf /tmp/downloaded_packages/ /tmp/*.rds 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:49:35 GMT
CMD ["R"]
```

-	Layers:
	-	`sha256:bb3f8bf18583e80de62777884a823b287d9b32bc3ad3fe673ef8fe64a8d385d6`  
		Last Modified: Tue, 24 Nov 2026 03:39:38 GMT  
		Size: 49.9 MB (49863269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4f036cd9af7612fd4bb4697add524ae5dc67d61e8337d093d4df68df3119a2e`  
		Last Modified: Tue, 24 Nov 2026 04:50:22 GMT  
		Size: 3.3 KB (3307 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:450970480b93ccccfadf4ec187e359cb99404229076f4ec1c355b93ae8fd21e8`  
		Last Modified: Tue, 24 Nov 2026 04:50:23 GMT  
		Size: 27.2 MB (27163306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:435f86df5429188e0ecd8feb5fee92bb02fa6a3bf1dcbe71498fa3464ce5ed65`  
		Last Modified: Tue, 24 Nov 2026 04:50:22 GMT  
		Size: 924.7 KB (924704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d05b3859c9d43943dfaa8e28827135620141f987d3b6aa9d6e59f5610a4e1ad`  
		Last Modified: Tue, 24 Nov 2026 04:50:22 GMT  
		Size: 419.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc4f9eac0134651b661a7d3fd41c487b9c7512739182aa36545583d681037a6d`  
		Last Modified: Tue, 24 Nov 2026 04:50:27 GMT  
		Size: 273.4 MB (273355939 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `r-base:4.6.2` - unknown; unknown

```console
$ docker pull r-base@sha256:cb217baba7abcc170c0dc187cfb867e2bb74084f5058426c7967a5146fb47e4d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12911877 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72d21de7304c293365c20000a9432cb59042b6d56d77dd09071324a3aca3c866`

```dockerfile
```

-	Layers:
	-	`sha256:83f4465386337730e2fdbdd78e8c9d3ad719c0ad4235ab91e790a376c6da72c0`  
		Last Modified: Tue, 24 Nov 2026 04:50:23 GMT  
		Size: 12.9 MB (12892718 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d858a05e31520f47d2cd4f8f73e88e836bcfe03280ed8b557bcd4a5be01251c9`  
		Last Modified: Tue, 24 Nov 2026 04:50:22 GMT  
		Size: 19.2 KB (19159 bytes)  
		MIME: application/vnd.in-toto+json

## `r-base:latest`

```console
$ docker pull r-base@sha256:e9dfd1e92f2c411dc387d1b4eb6503a2d77736361dcdae6eb0933c4c6d2c4fe2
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
$ docker pull r-base@sha256:de534ffcb31e4e819a5d7736038bb4b2a6d95cb7c0b4c3d0c7e8890c6c691898
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.6 MB (379592688 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a80007587c5ab711a4ab6b095f41e70a8f458908303bd89c22b8b75095a7bb22`
-	Default Command: `["R"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'testing' '@1795392000'
# Tue, 24 Nov 2026 06:35:37 GMT
LABEL org.opencontainers.image.licenses=GPL-2.0-or-later org.opencontainers.image.source=https://github.com/rocker-org/rocker org.opencontainers.image.vendor=Rocker Project org.opencontainers.image.authors=Dirk Eddelbuettel <edd@debian.org>
# Tue, 24 Nov 2026 06:35:37 GMT
RUN useradd -s /bin/bash -m docker 	&& usermod -a -G staff docker # buildkit
# Tue, 24 Nov 2026 06:36:04 GMT
RUN apt-get update 	&& apt-get install -y --no-install-recommends 		ed 		less 		locales 		vim-tiny 		wget 		ca-certificates 		fonts-texgyre 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 06:36:07 GMT
RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen 	&& locale-gen en_US.utf8 	&& /usr/sbin/update-locale LANG=en_US.UTF-8 # buildkit
# Tue, 24 Nov 2026 06:36:07 GMT
ENV LC_ALL=en_US.UTF-8
# Tue, 24 Nov 2026 06:36:07 GMT
ENV LANG=en_US.UTF-8
# Tue, 24 Nov 2026 06:36:07 GMT
RUN echo "Types: deb" > /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "URIs: http://deb.debian.org/debian/" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Suites: sid" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Components: main" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg" >> /etc/apt/sources.list.d/debian-unstable.sources         && echo 'APT::Default-Release "testing";' > /etc/apt/apt.conf.d/default         && echo 'APT::Install-Recommends "false";' > /etc/apt/apt.conf.d/90local-no-recommends # buildkit
# Tue, 24 Nov 2026 06:36:07 GMT
ENV R_BASE_VERSION=4.6.2
# Tue, 24 Nov 2026 06:38:04 GMT
RUN apt-get update         && apt-get install -y -t unstable --no-install-recommends                 libopenblas0-pthread 		littler                 r-cran-docopt                 r-cran-littler 		r-base=${R_BASE_VERSION}-* 		r-base-dev=${R_BASE_VERSION}-*                 r-base-core=${R_BASE_VERSION}-* 		r-recommended=${R_BASE_VERSION}-* 	&& chown root:staff "/usr/local/lib/R/site-library" 	&& chmod g+ws "/usr/local/lib/R/site-library" 	&& ln -s /usr/lib/R/site-library/littler/examples/install.r /usr/local/bin/install.r 	&& ln -s /usr/lib/R/site-library/littler/examples/install2.r /usr/local/bin/install2.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installBioc.r /usr/local/bin/installBioc.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installDeps.r /usr/local/bin/installDeps.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installGithub.r /usr/local/bin/installGithub.r 	&& ln -s /usr/lib/R/site-library/littler/examples/testInstalled.r /usr/local/bin/testInstalled.r 	&& rm -rf /tmp/downloaded_packages/ /tmp/*.rds 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 06:38:04 GMT
CMD ["R"]
```

-	Layers:
	-	`sha256:41fc97a0dfedf7e7f772faaf975303a5634001f6f86dc376b2fedd8ee24a8b32`  
		Last Modified: Tue, 24 Nov 2026 03:42:14 GMT  
		Size: 55.4 MB (55430737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3da286c1993d2e519cd86ae1d545563edf223dfd5a5b1ef22e6344de2458b1f`  
		Last Modified: Tue, 24 Nov 2026 06:39:28 GMT  
		Size: 3.3 KB (3311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f11b643368ba9ca5f94aa51a9b0a6786dd226b88613fb2ad2e1acf78a6fefc3`  
		Last Modified: Tue, 24 Nov 2026 06:39:30 GMT  
		Size: 27.6 MB (27551078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c7698309f12a2c534d7db49f856348daef861f4eec285e26ac4f4539b5a9e3a`  
		Last Modified: Tue, 24 Nov 2026 06:39:28 GMT  
		Size: 868.6 KB (868647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9385e576e2485091f77e1b0777fdd24639f0510d4deadab2cc86365200d52b0d`  
		Last Modified: Tue, 24 Nov 2026 06:39:29 GMT  
		Size: 419.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:399483bf73822906c23171622129681146a1df4c06fafd2e29572aa5ef1454a6`  
		Last Modified: Tue, 24 Nov 2026 06:39:36 GMT  
		Size: 295.7 MB (295738496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `r-base:latest` - unknown; unknown

```console
$ docker pull r-base@sha256:3206a014e916aa6db5092ab1d62eb7e31948f7b02a45589c817fe3d67d2a07f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13096015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2cfc9ce2ea183609b3cd72911771c8220ef7c8568397be389bd5de28d3fad66`

```dockerfile
```

-	Layers:
	-	`sha256:4fd798707fede24eaa7781321e5d5f125ba157ab5a99a19e4c7319d526b97e4d`  
		Last Modified: Tue, 24 Nov 2026 06:39:29 GMT  
		Size: 13.1 MB (13076815 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:63715f8696ea3f1f63d531fbcd6024333e9b014808d0499cf10fb7fbd77b155d`  
		Last Modified: Tue, 24 Nov 2026 06:39:28 GMT  
		Size: 19.2 KB (19200 bytes)  
		MIME: application/vnd.in-toto+json

### `r-base:latest` - linux; s390x

```console
$ docker pull r-base@sha256:ee34bd43c2260d2dc6f1870faae01a09d39f9745a1dff63aae7c5f812d3f956d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **351.3 MB (351310944 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7091b6defdc2481ee33eb4ac7218f90fc983a8881a7e9609bde7b1ba19671094`
-	Default Command: `["R"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'testing' '@1795392000'
# Tue, 24 Nov 2026 04:48:37 GMT
LABEL org.opencontainers.image.licenses=GPL-2.0-or-later org.opencontainers.image.source=https://github.com/rocker-org/rocker org.opencontainers.image.vendor=Rocker Project org.opencontainers.image.authors=Dirk Eddelbuettel <edd@debian.org>
# Tue, 24 Nov 2026 04:48:37 GMT
RUN useradd -s /bin/bash -m docker 	&& usermod -a -G staff docker # buildkit
# Tue, 24 Nov 2026 04:48:45 GMT
RUN apt-get update 	&& apt-get install -y --no-install-recommends 		ed 		less 		locales 		vim-tiny 		wget 		ca-certificates 		fonts-texgyre 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:48:46 GMT
RUN echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen 	&& locale-gen en_US.utf8 	&& /usr/sbin/update-locale LANG=en_US.UTF-8 # buildkit
# Tue, 24 Nov 2026 04:48:46 GMT
ENV LC_ALL=en_US.UTF-8
# Tue, 24 Nov 2026 04:48:46 GMT
ENV LANG=en_US.UTF-8
# Tue, 24 Nov 2026 04:48:46 GMT
RUN echo "Types: deb" > /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "URIs: http://deb.debian.org/debian/" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Suites: sid" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Components: main" >> /etc/apt/sources.list.d/debian-unstable.sources 	&& echo "Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg" >> /etc/apt/sources.list.d/debian-unstable.sources         && echo 'APT::Default-Release "testing";' > /etc/apt/apt.conf.d/default         && echo 'APT::Install-Recommends "false";' > /etc/apt/apt.conf.d/90local-no-recommends # buildkit
# Tue, 24 Nov 2026 04:48:46 GMT
ENV R_BASE_VERSION=4.6.2
# Tue, 24 Nov 2026 04:49:35 GMT
RUN apt-get update         && apt-get install -y -t unstable --no-install-recommends                 libopenblas0-pthread 		littler                 r-cran-docopt                 r-cran-littler 		r-base=${R_BASE_VERSION}-* 		r-base-dev=${R_BASE_VERSION}-*                 r-base-core=${R_BASE_VERSION}-* 		r-recommended=${R_BASE_VERSION}-* 	&& chown root:staff "/usr/local/lib/R/site-library" 	&& chmod g+ws "/usr/local/lib/R/site-library" 	&& ln -s /usr/lib/R/site-library/littler/examples/install.r /usr/local/bin/install.r 	&& ln -s /usr/lib/R/site-library/littler/examples/install2.r /usr/local/bin/install2.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installBioc.r /usr/local/bin/installBioc.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installDeps.r /usr/local/bin/installDeps.r 	&& ln -s /usr/lib/R/site-library/littler/examples/installGithub.r /usr/local/bin/installGithub.r 	&& ln -s /usr/lib/R/site-library/littler/examples/testInstalled.r /usr/local/bin/testInstalled.r 	&& rm -rf /tmp/downloaded_packages/ /tmp/*.rds 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:49:35 GMT
CMD ["R"]
```

-	Layers:
	-	`sha256:bb3f8bf18583e80de62777884a823b287d9b32bc3ad3fe673ef8fe64a8d385d6`  
		Last Modified: Tue, 24 Nov 2026 03:39:38 GMT  
		Size: 49.9 MB (49863269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4f036cd9af7612fd4bb4697add524ae5dc67d61e8337d093d4df68df3119a2e`  
		Last Modified: Tue, 24 Nov 2026 04:50:22 GMT  
		Size: 3.3 KB (3307 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:450970480b93ccccfadf4ec187e359cb99404229076f4ec1c355b93ae8fd21e8`  
		Last Modified: Tue, 24 Nov 2026 04:50:23 GMT  
		Size: 27.2 MB (27163306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:435f86df5429188e0ecd8feb5fee92bb02fa6a3bf1dcbe71498fa3464ce5ed65`  
		Last Modified: Tue, 24 Nov 2026 04:50:22 GMT  
		Size: 924.7 KB (924704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d05b3859c9d43943dfaa8e28827135620141f987d3b6aa9d6e59f5610a4e1ad`  
		Last Modified: Tue, 24 Nov 2026 04:50:22 GMT  
		Size: 419.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc4f9eac0134651b661a7d3fd41c487b9c7512739182aa36545583d681037a6d`  
		Last Modified: Tue, 24 Nov 2026 04:50:27 GMT  
		Size: 273.4 MB (273355939 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `r-base:latest` - unknown; unknown

```console
$ docker pull r-base@sha256:cb217baba7abcc170c0dc187cfb867e2bb74084f5058426c7967a5146fb47e4d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12911877 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72d21de7304c293365c20000a9432cb59042b6d56d77dd09071324a3aca3c866`

```dockerfile
```

-	Layers:
	-	`sha256:83f4465386337730e2fdbdd78e8c9d3ad719c0ad4235ab91e790a376c6da72c0`  
		Last Modified: Tue, 24 Nov 2026 04:50:23 GMT  
		Size: 12.9 MB (12892718 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d858a05e31520f47d2cd4f8f73e88e836bcfe03280ed8b557bcd4a5be01251c9`  
		Last Modified: Tue, 24 Nov 2026 04:50:22 GMT  
		Size: 19.2 KB (19159 bytes)  
		MIME: application/vnd.in-toto+json
