## `perl:devel-slim-forky`

```console
$ docker pull perl@sha256:e8919f6c206977c1631836d9104bf9813aebaa341363e03da7ec0217b3b05645
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `perl:devel-slim-forky` - linux; amd64

```console
$ docker pull perl@sha256:5190fcd7fc9c11878b029c1e6a61029351066a49ec82b1be541e47205f3b2a5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.7 MB (63716698 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4d21e21081b6b557b973ce7c968ffdafdf7b37ca9d966980220a83eaeac6e60`
-	Default Command: `["perl5.45.5","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:50:55 GMT
WORKDIR /usr/src/perl
# Sat, 19 Dec 2026 02:55:29 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/E/EH/EHERMAN/perl-5.45.5.tar.gz -o perl-5.45.5.tar.gz     && echo '43942ec8a80396abe4d688a6abbc27287442a8073e1a563fb70feb74676db131 *perl-5.45.5.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.5.tar.gz -C /usr/src/perl     && rm perl-5.45.5.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-1.96.tar.gz'     && echo 'ab213691685fb2a576c669cbc8d9266f8165a31563ad15b7c4030b94adfc0753 *Net-SSLeay-1.96.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-1.96.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-1.96* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Sat, 19 Dec 2026 02:55:29 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:55:29 GMT
CMD ["perl5.45.5" "-de0"]
```

-	Layers:
	-	`sha256:eb7c34be919fdf2bf8716fadec96ffcfc9393756591b0351c393bbb65faaf5fc`  
		Last Modified: Sat, 19 Dec 2026 01:16:37 GMT  
		Size: 31.7 MB (31699674 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bcfd0844f1570433c0508257c53f4eee81021549daec2c885059987e0e7f00b`  
		Last Modified: Sat, 19 Dec 2026 02:55:44 GMT  
		Size: 134.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e806e9824f0e4d3e53c7c737775aa7c0b82d960c2ddea1fdfc38ecf2d0664860`  
		Last Modified: Sat, 19 Dec 2026 02:55:45 GMT  
		Size: 32.0 MB (32016758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e53015fa9938366d544bd623286dadd72ab13470b52b81c6cfdae861130008b`  
		Last Modified: Sat, 19 Dec 2026 02:55:44 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-forky` - unknown; unknown

```console
$ docker pull perl@sha256:418370f411ea3f3c4f0b3f07bc13dafbd556a4783eb11b11444fd670b3394ea5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4091757 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ca2b3d3d594233570d018077c55c9012a192ced88161fe272f17674473f1ffb`

```dockerfile
```

-	Layers:
	-	`sha256:fa4d363edc0e0befa7bdd826d083ffffea79c8588443436f62b5b6e99bfb1726`  
		Last Modified: Sat, 19 Dec 2026 02:55:45 GMT  
		Size: 4.1 MB (4073550 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1bc2c73e207eefe697ced1814dc71fedeb6a7749b932ef7050ed0201220ee3b3`  
		Last Modified: Sat, 19 Dec 2026 02:55:44 GMT  
		Size: 18.2 KB (18207 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-slim-forky` - linux; arm variant v7

```console
$ docker pull perl@sha256:c33b81102aa7de80b54457b935459bb7280bd4dccae1fe3cdd175e513a0085f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.7 MB (55676819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84a61738ee6b9b9a050529047e4e68979855193d7872603b025132e491b15f1c`
-	Default Command: `["perl5.45.5","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 03:30:10 GMT
WORKDIR /usr/src/perl
# Sat, 19 Dec 2026 03:36:21 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/E/EH/EHERMAN/perl-5.45.5.tar.gz -o perl-5.45.5.tar.gz     && echo '43942ec8a80396abe4d688a6abbc27287442a8073e1a563fb70feb74676db131 *perl-5.45.5.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.5.tar.gz -C /usr/src/perl     && rm perl-5.45.5.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-1.96.tar.gz'     && echo 'ab213691685fb2a576c669cbc8d9266f8165a31563ad15b7c4030b94adfc0753 *Net-SSLeay-1.96.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-1.96.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-1.96* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Sat, 19 Dec 2026 03:36:21 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 03:36:21 GMT
CMD ["perl5.45.5" "-de0"]
```

-	Layers:
	-	`sha256:5422d7346ea00e0a8187fa5016a5569fbf74966a7bbc2184bb6aa9ce65b29830`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 27.6 MB (27590197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e09a0ea65e47562cb8399c243efc6fbd88b41da94143f61e06085a4054693af0`  
		Last Modified: Sat, 19 Dec 2026 03:36:36 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62cc8963d7a3dc1ed0d8ef5b31982df70706277e8190136292c78eb7d02a579f`  
		Last Modified: Sat, 19 Dec 2026 03:36:36 GMT  
		Size: 28.1 MB (28086356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a85fdcbaaa733119321f26b6c6dd53b788cf3637671b67bbb45fa44414082503`  
		Last Modified: Sat, 19 Dec 2026 03:36:36 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-forky` - unknown; unknown

```console
$ docker pull perl@sha256:dd72357500a340e99df216c878379da1afc7fe687cc36582d93e630759332586
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4084248 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11298b3796d237319beebff45a9f283086b0326ddee54f00530f962a8e67d438`

```dockerfile
```

-	Layers:
	-	`sha256:6ec2d378155e28239b39f1ac0611016824670a99fa9fc9b895589a56242d7755`  
		Last Modified: Sat, 19 Dec 2026 03:36:36 GMT  
		Size: 4.1 MB (4065969 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:15135b52fb51d996e55661d8a263125eb09adeb44fef2f730321bf1d8b388345`  
		Last Modified: Sat, 19 Dec 2026 03:36:36 GMT  
		Size: 18.3 KB (18279 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-slim-forky` - linux; arm64 variant v8

```console
$ docker pull perl@sha256:8ec64f62dc966599060fc9aa7ccd11d2037d89815b90ac47065ceeb0e67fd71a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.1 MB (62060736 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb1a1972d1139c518790e5137f17973056788566d3db03540ea24a13c0050748`
-	Default Command: `["perl5.45.5","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:55:40 GMT
WORKDIR /usr/src/perl
# Sat, 19 Dec 2026 03:00:45 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/E/EH/EHERMAN/perl-5.45.5.tar.gz -o perl-5.45.5.tar.gz     && echo '43942ec8a80396abe4d688a6abbc27287442a8073e1a563fb70feb74676db131 *perl-5.45.5.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.5.tar.gz -C /usr/src/perl     && rm perl-5.45.5.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-1.96.tar.gz'     && echo 'ab213691685fb2a576c669cbc8d9266f8165a31563ad15b7c4030b94adfc0753 *Net-SSLeay-1.96.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-1.96.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-1.96* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Sat, 19 Dec 2026 03:00:45 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 03:00:45 GMT
CMD ["perl5.45.5" "-de0"]
```

-	Layers:
	-	`sha256:95fbf5c65486d96b3035c28a9de94f4ce65eacbb6a032fe8e26d78a01bcc85d5`  
		Last Modified: Sat, 19 Dec 2026 01:16:16 GMT  
		Size: 30.8 MB (30796134 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df94cefe4ff9525312234e5e4396b0c9dfacb999d971753a0b296c2f90ff4c99`  
		Last Modified: Sat, 19 Dec 2026 03:01:01 GMT  
		Size: 134.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec9ea1b9d517da925360143c8e238e6e9ae857306878083fbf2105e0730c8375`  
		Last Modified: Sat, 19 Dec 2026 03:01:01 GMT  
		Size: 31.3 MB (31264337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6f5f05499966c6cb5eac29b4654ba813ae667ca4fcaebeb862c86364f04c3b2`  
		Last Modified: Sat, 19 Dec 2026 03:01:01 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-forky` - unknown; unknown

```console
$ docker pull perl@sha256:336f3dad362e0f4c6896d65c335f3c545a3d296c709110980824efbc82e73b5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4087133 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac055cd0a323e45d17b80bf0e5cb7490cccdfd3e3a4c53c7dacc49a208561909`

```dockerfile
```

-	Layers:
	-	`sha256:914da0b550d1719099f3d221fef8258db9e7c1e5d93a9c9ee9e363f6166b3fc6`  
		Last Modified: Sat, 19 Dec 2026 03:01:01 GMT  
		Size: 4.1 MB (4068833 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:23d79630383fc894f5db8fa99720e685fc10079a6ed048627e69590a3ca1fafd`  
		Last Modified: Sat, 19 Dec 2026 03:01:00 GMT  
		Size: 18.3 KB (18300 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-slim-forky` - linux; ppc64le

```console
$ docker pull perl@sha256:f00c436817127ad2d3dd1fb063396f2cd8184e7120b81e868c499b309f825ce2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **68.8 MB (68774172 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c248dab06623a73c06cf12f5e836b36a73feee7fe4a4fc9c3226dc4701323a77`
-	Default Command: `["perl5.45.5","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 06:09:32 GMT
WORKDIR /usr/src/perl
# Sat, 19 Dec 2026 06:19:13 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/E/EH/EHERMAN/perl-5.45.5.tar.gz -o perl-5.45.5.tar.gz     && echo '43942ec8a80396abe4d688a6abbc27287442a8073e1a563fb70feb74676db131 *perl-5.45.5.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.5.tar.gz -C /usr/src/perl     && rm perl-5.45.5.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-1.96.tar.gz'     && echo 'ab213691685fb2a576c669cbc8d9266f8165a31563ad15b7c4030b94adfc0753 *Net-SSLeay-1.96.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-1.96.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-1.96* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Sat, 19 Dec 2026 06:19:13 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 06:19:13 GMT
CMD ["perl5.45.5" "-de0"]
```

-	Layers:
	-	`sha256:597ccaf38f6320e829bfba16e88a547f2c7457135be690c19e5bf6a0eadfcbc5`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 36.3 MB (36269445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9eec69faffbac72e4b221230443c6ab06879967f1e85a48800b92d6f49d7fc34`  
		Last Modified: Sat, 19 Dec 2026 06:19:46 GMT  
		Size: 134.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6a0a565ffeca9bd49f35fe2b5524da930dc3563452d5aa2170ca95ac9f3b5aa`  
		Last Modified: Sat, 19 Dec 2026 06:19:47 GMT  
		Size: 32.5 MB (32504461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85300561a71928eb9e658d5756fdcc46468d3dab35bf1cd57437cfdebc41879d`  
		Last Modified: Sat, 19 Dec 2026 06:19:46 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-forky` - unknown; unknown

```console
$ docker pull perl@sha256:24d60f2cc1d1a9aaa9bc0118a95eb23b4d64dce943730daaea245af0c9993808
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4088332 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d202b7f8769cf7930fc77743eae5f8fd59c18e94ceb3263b30ad8a4b0a4b6ddc`

```dockerfile
```

-	Layers:
	-	`sha256:0d2035b047c640d0c63bc3ea97e6da87c59b6b12be6015d6653322ce9468ed5c`  
		Last Modified: Sat, 19 Dec 2026 06:19:46 GMT  
		Size: 4.1 MB (4070087 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fbbe53ad14c9facf3fbc9e99977369e119f1090485b18bfb7fd7d7d539d812ed`  
		Last Modified: Sat, 19 Dec 2026 06:19:46 GMT  
		Size: 18.2 KB (18245 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-slim-forky` - linux; riscv64

```console
$ docker pull perl@sha256:53445e056d99e1681dbaa73f06d09beeabdd5bc668d7bac04513b4a58534479d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **75.0 MB (74981261 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:161ea7099e38aaa3dd78125bb02a466697d9bcae37219889ffc0b102258a8a11`
-	Default Command: `["perl5.45.5","-de0"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'forky' '@1795392000'
# Fri, 27 Nov 2026 12:15:55 GMT
WORKDIR /usr/src/perl
# Fri, 27 Nov 2026 13:35:38 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/E/EH/EHERMAN/perl-5.45.5.tar.gz -o perl-5.45.5.tar.gz     && echo '43942ec8a80396abe4d688a6abbc27287442a8073e1a563fb70feb74676db131 *perl-5.45.5.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.5.tar.gz -C /usr/src/perl     && rm perl-5.45.5.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-1.96.tar.gz'     && echo 'ab213691685fb2a576c669cbc8d9266f8165a31563ad15b7c4030b94adfc0753 *Net-SSLeay-1.96.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-1.96.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-1.96* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Fri, 27 Nov 2026 13:35:38 GMT
WORKDIR /usr/src/app
# Fri, 27 Nov 2026 13:35:38 GMT
CMD ["perl5.45.5" "-de0"]
```

-	Layers:
	-	`sha256:bfa7984160ff0cbb427e9b6a9338d3736ffa9003e6d47ea82d6cf126dd9271f3`  
		Last Modified: Tue, 24 Nov 2026 03:42:41 GMT  
		Size: 28.8 MB (28827258 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e473235e79fb7376e6fe451513fa9ed91ce41c03ef3226d3a92d280b6fcfede`  
		Last Modified: Fri, 27 Nov 2026 13:38:17 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f15fad68e4ea158dcc7104c1c0f63089ed1ce0d02d345632775f64dbc54bcd42`  
		Last Modified: Fri, 27 Nov 2026 13:38:24 GMT  
		Size: 46.2 MB (46153738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:129abc25dc7472d43c2826620cabad8bb2acb47755a9bb005f79be0337d9eecc`  
		Last Modified: Fri, 27 Nov 2026 13:38:17 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-forky` - unknown; unknown

```console
$ docker pull perl@sha256:eb3a05fc439dadc201d7768eb8d57617a823dd79a598687f0b4fc7650870cbe1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4055813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:514336b4bf896e0fc488b5cfb15c779614bd411d554b47d6bccfe124e7d679ae`

```dockerfile
```

-	Layers:
	-	`sha256:dbd1d673d2d73f2a37a86e2425bd7f53a9cf857bbef398f7a5051193ad214593`  
		Last Modified: Fri, 27 Nov 2026 13:38:18 GMT  
		Size: 4.0 MB (4037567 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9279ba7c67fcdc70ee598878331e5d3cf8acc69cdf56eafea171d2544a8f3ee6`  
		Last Modified: Fri, 27 Nov 2026 13:38:17 GMT  
		Size: 18.2 KB (18246 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-slim-forky` - linux; s390x

```console
$ docker pull perl@sha256:d4b9c6b76204d6df33446f296de254698a2c004065588bd227366b8eb64c6610
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.6 MB (61625821 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e23f91f4f3be69d73b30e6ec5513ab9bfff47e01d9d4feb956cefee4183428ff`
-	Default Command: `["perl5.45.5","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 03:39:19 GMT
WORKDIR /usr/src/perl
# Sat, 19 Dec 2026 03:47:07 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/E/EH/EHERMAN/perl-5.45.5.tar.gz -o perl-5.45.5.tar.gz     && echo '43942ec8a80396abe4d688a6abbc27287442a8073e1a563fb70feb74676db131 *perl-5.45.5.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.5.tar.gz -C /usr/src/perl     && rm perl-5.45.5.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-1.96.tar.gz'     && echo 'ab213691685fb2a576c669cbc8d9266f8165a31563ad15b7c4030b94adfc0753 *Net-SSLeay-1.96.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-1.96.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-1.96* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Sat, 19 Dec 2026 03:47:07 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 03:47:07 GMT
CMD ["perl5.45.5" "-de0"]
```

-	Layers:
	-	`sha256:71132e01fe43bf12dbf8537141c9ef3b5a31d4ac33e3c075da7dcd8fa21be738`  
		Last Modified: Sat, 19 Dec 2026 01:15:29 GMT  
		Size: 30.7 MB (30699870 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cce846f4278dbc828171e1da3125cd8910ce549d7d11380510d2858d2bfe15f`  
		Last Modified: Sat, 19 Dec 2026 03:47:34 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eaa50bd9e55107003da897d2fe9acb159ad535cfd3284dea89a0e456757480a2`  
		Last Modified: Sat, 19 Dec 2026 03:47:35 GMT  
		Size: 30.9 MB (30925685 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b3e40597c6f952672cfb667127184f3a68f0236e511428aafbde7929a477a65`  
		Last Modified: Sat, 19 Dec 2026 03:47:34 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-forky` - unknown; unknown

```console
$ docker pull perl@sha256:f2d95d9ae0fde76d75edd516459e7b4bd34ef600f96455880098a9048aa2ca39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4084017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f758e562a393f5780fe6f8b66ae248b31683708cd75b3ff2ac90ea9ebbb34260`

```dockerfile
```

-	Layers:
	-	`sha256:be06f99803bad43570d01863afa6ca2ab931c79e7c38e4252b951966efdca4c2`  
		Last Modified: Sat, 19 Dec 2026 03:47:34 GMT  
		Size: 4.1 MB (4065809 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:953e45f0fd2b0593d213b5138fb109b11d25b22c5dad6308f787408ae101aef3`  
		Last Modified: Sat, 19 Dec 2026 03:47:34 GMT  
		Size: 18.2 KB (18208 bytes)  
		MIME: application/vnd.in-toto+json
