## `perl:devel-trixie`

```console
$ docker pull perl@sha256:fb1f48ebe3b8569259db0213371eb0b71ae5c69468c2107be7dd4ee0463775f5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v5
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

### `perl:devel-trixie` - linux; amd64

```console
$ docker pull perl@sha256:888af6460e22f59787e3020ef48b544b8b0bd36d7aae2e34ae89b5b4cab51983
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **397.4 MB (397373905 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad259827025ff851d0be49287e5ecc3f785507fcee9ab4c97e987cc66626b719`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:26:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:41 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Tue, 22 Dec 2026 00:45:26 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 00:59:16 GMT
RUN true     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && true     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 00:59:16 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 00:59:16 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:698d49b613c78a19f8c2d838a0048c4fc6942f43eb91b6a85d83ed5b1696a360`  
		Last Modified: Sat, 19 Dec 2026 02:40:57 GMT  
		Size: 25.6 MB (25619242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd02494ead16a1ff24a4c73be11e5c9019b55a7e0ebf1eba25a4a363e9e48cc2`  
		Last Modified: Sat, 19 Dec 2026 03:26:42 GMT  
		Size: 68.0 MB (68012946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1f6b78086fc3a0080de98def43aec85e44468b25730b2fd3394925678353fec`  
		Last Modified: Sat, 19 Dec 2026 04:16:26 GMT  
		Size: 237.5 MB (237546633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76046ed3d79c8a43452cb80cc02ce18ca8377fa5e2f2edea1b5d561d199e9da9`  
		Last Modified: Tue, 22 Dec 2026 00:50:05 GMT  
		Size: 136.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28effc21e28d319e4dc588c45edf89f294463051a5873b994678e85b7501e78e`  
		Last Modified: Tue, 22 Dec 2026 00:59:39 GMT  
		Size: 16.7 MB (16690823 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc52c37d4e7e9ba6fcc4d4c7bd77107615cc526ba0ed9e2c1f3f4df4ddb24f51`  
		Last Modified: Tue, 22 Dec 2026 00:59:39 GMT  
		Size: 133.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-trixie` - unknown; unknown

```console
$ docker pull perl@sha256:7509fd7b6dd40671328e55352fcc56ad2d12419d209c3cb65e1f4566d573ccf9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.5 MB (17522320 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:75d7c56fd1b74e0b0351ef0a764e9d240df3c38e9c73578b1aba2acfa609d6d4`

```dockerfile
```

-	Layers:
	-	`sha256:590eee3cba17cf3ff48a5a6e1889507d175c9d917d1eb4ce9c2cce3fd0481d99`  
		Last Modified: Tue, 22 Dec 2026 00:59:39 GMT  
		Size: 17.5 MB (17503867 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a35e0439037b169109557e1497375bdb02fcdecbdf9c38def6a560cacbb62be`  
		Last Modified: Tue, 22 Dec 2026 00:59:39 GMT  
		Size: 18.5 KB (18453 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-trixie` - linux; arm variant v5

```console
$ docker pull perl@sha256:de3e15d455af0dc363ab2cf8af2a8421cdbacc3807f8013c650cd2ea895dd33b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **360.7 MB (360682190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77a1331e4253bc1b9918e43b93f1b131a60cdf45d20aec25927bcfe3ad8a862b`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:03:29 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:44:34 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Tue, 22 Dec 2026 00:42:46 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 01:00:55 GMT
RUN true     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && true     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 01:00:55 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 01:00:55 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:9ea4fc3bbcab2f7f4d3555a195179149f8622ac1fda2b398de6f5ad9e1205747`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 47.7 MB (47672406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f41fabf3aecec3351cee762229e08cda931cb238c8e0b34f256c173a18ecab30`  
		Last Modified: Sat, 19 Dec 2026 02:40:57 GMT  
		Size: 24.3 MB (24345012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00f82efeb3ef96ecf07445a117e14c6b330edbb00caa70435ae42748b796477d`  
		Last Modified: Sat, 19 Dec 2026 04:03:49 GMT  
		Size: 65.6 MB (65553417 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35a46e6b811b2a9c33d93eb41ef37205e93fce584d2efd35e3076c111204c177`  
		Last Modified: Sat, 19 Dec 2026 04:45:14 GMT  
		Size: 207.1 MB (207102096 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98687585b4e3b91b456f5baab8c99a8203bc0d5b957ea9280708f0d4e2e6d946`  
		Last Modified: Tue, 22 Dec 2026 00:48:40 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4356bd76d2f868dfd5264c3f07d33b6cf5d5b64a7ade4a815efc1263f148754a`  
		Last Modified: Tue, 22 Dec 2026 01:01:20 GMT  
		Size: 16.0 MB (16008992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b13860047f06fab33118e5f397dbe59b3165d342a646c9fd37bd9ff1b5c563b6`  
		Last Modified: Tue, 22 Dec 2026 01:01:20 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-trixie` - unknown; unknown

```console
$ docker pull perl@sha256:2b8afc4c6f8860c2e8dc846db3cd4600eecef9de252d61b847c926cc27c23617
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17273326 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:422aad7ede91812eadddcf30dcb1d761eddc242cb41df14b2d6f1cab01c6a778`

```dockerfile
```

-	Layers:
	-	`sha256:b9533aa827d8377f37efcd090fe0bf42095b083b04ff0362914267ec3a7be7b7`  
		Last Modified: Tue, 22 Dec 2026 01:01:20 GMT  
		Size: 17.3 MB (17254777 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:72bc34fd76f62039935c7d8c3fde43a2da465d5590e45d0fac7a830c367fe768`  
		Last Modified: Tue, 22 Dec 2026 01:01:20 GMT  
		Size: 18.5 KB (18549 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-trixie` - linux; arm variant v7

```console
$ docker pull perl@sha256:211c8c2da2d5e5b3cc1fe9d5795bc52a17cb30061ef2bfba7dc53640fd6e70f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **342.9 MB (342928103 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a5773ccb4ef61b6ac9bf65039c8881b8256fc97a504860f34194ef83ea9dffa`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:46:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:15:15 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Tue, 22 Dec 2026 00:52:11 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 01:10:53 GMT
RUN true     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && true     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 01:10:53 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 01:10:53 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:bfb052dbbc087b43ce2db26f6b755534d2cb4d8e4f22fb868a0089e835c44bdc`  
		Last Modified: Sat, 19 Dec 2026 01:15:38 GMT  
		Size: 45.9 MB (45939620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bad013d7a23ad217b11862c624ecd47480758b2eb200a2af68dc78247309143`  
		Last Modified: Sat, 19 Dec 2026 03:19:28 GMT  
		Size: 23.6 MB (23617596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22a07981bf765391e8ecd2d541158d255d506803a9bc057f1d0e268b1cce50b9`  
		Last Modified: Sat, 19 Dec 2026 04:46:47 GMT  
		Size: 62.9 MB (62948932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40cb3cf28408eeb4ace9ce1a990be3dec17765298517633f683335a371550f8a`  
		Last Modified: Sat, 19 Dec 2026 05:15:52 GMT  
		Size: 194.6 MB (194605373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54cbc5a7d26807e703c323ee80e591d3303284011197805b0aad5a59e93e8fc9`  
		Last Modified: Tue, 22 Dec 2026 00:57:55 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6442e97099efdc7c3095def5c6fca6bf80c0e4d9d4501ab23389ecfdddc56790`  
		Last Modified: Tue, 22 Dec 2026 01:11:18 GMT  
		Size: 15.8 MB (15816315 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52cfab0f33ed75ec959d5224755208f25dbe66b811089004b9e9af6984e08500`  
		Last Modified: Tue, 22 Dec 2026 01:11:17 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-trixie` - unknown; unknown

```console
$ docker pull perl@sha256:19ffaee671dc8be1d8bf4ebc8a52cc5152e1f4dbb9392d83f14aa274d34c1083
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17279122 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fbab622a94d4d49b04e50964e1e0a0f5255fa311a5d7326a405df7052a310f7a`

```dockerfile
```

-	Layers:
	-	`sha256:4b5962e3749832424a70982083b70834c6b66b73cbb5cc09a9718946bd9f8808`  
		Last Modified: Tue, 22 Dec 2026 01:11:18 GMT  
		Size: 17.3 MB (17260573 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ebd66f0daecc33641b3c5e116dcaaa780bc1701420013e4467e5a7f02856dc44`  
		Last Modified: Tue, 22 Dec 2026 01:11:17 GMT  
		Size: 18.5 KB (18549 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-trixie` - linux; arm64 variant v8

```console
$ docker pull perl@sha256:3866251648f11e31ce888232b5667ec6f179b1c76133eed60b93fbf4dae5a744
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **386.9 MB (386875570 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:495095180b5cf163542b5b45d48c0e3a6999d332fe2f3e3b91b80f661ee6458a`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:17:41 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Tue, 22 Dec 2026 00:55:19 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 01:00:05 GMT
RUN true     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && true     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 01:00:05 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 01:00:05 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e2c2db761300f1c55dbcdd255d7f1b0675889d3a1f694f96b55ebe85d5c1278`  
		Last Modified: Sat, 19 Dec 2026 02:45:12 GMT  
		Size: 25.0 MB (25008775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:117cf2d9ddf0a3cf80855f0558d404992ce8466b932f30687c6f1c3c7bb36bad`  
		Last Modified: Sat, 19 Dec 2026 03:36:33 GMT  
		Size: 67.8 MB (67847012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b735d3a54ecd38e52f2177bcedc52102dafa6de9d00e8a4e6cc2dabf58db5302`  
		Last Modified: Sat, 19 Dec 2026 04:18:27 GMT  
		Size: 227.5 MB (227513768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ba0cb2e21f035a5a4a14782f69eef9fd679b2d60bdae35ae797246ad986e190`  
		Last Modified: Tue, 22 Dec 2026 01:00:33 GMT  
		Size: 136.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5118dafac6416a7f6a9909d6c2f32d0c2c54bc5986721522948328abb540ca1`  
		Last Modified: Tue, 22 Dec 2026 01:00:34 GMT  
		Size: 16.6 MB (16637681 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbfa77f9ac3f44d2e1d71b105a871d0a6c3da633f8d3c79e846c8e306865b0bb`  
		Last Modified: Tue, 22 Dec 2026 01:00:33 GMT  
		Size: 133.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-trixie` - unknown; unknown

```console
$ docker pull perl@sha256:d2c96e21ff7cfb9f2d15610261dfdcf709938c27185c2a4f7a78055f6193207a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.6 MB (17603776 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f659204f456dcbf5a3870e3e7de71a8228527309b4d1f98a7cc7ceb42c71fd6d`

```dockerfile
```

-	Layers:
	-	`sha256:72c0a2007daf8de534de062e149b66494518ce4fca625ba8659b05ef7454b400`  
		Last Modified: Tue, 22 Dec 2026 01:00:34 GMT  
		Size: 17.6 MB (17585195 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:14245bfabbbb290776564dd9308273e6310e3dacacce12bff4c868177ade416b`  
		Last Modified: Tue, 22 Dec 2026 01:00:33 GMT  
		Size: 18.6 KB (18581 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-trixie` - linux; ppc64le

```console
$ docker pull perl@sha256:372c9514bf113b8cab468c4035a9c5b91796105f0eeebf99efb26d31f0b51f59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **402.9 MB (402904320 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd9760df6fec4c0caece085f3f5ed11d78ae32e5cc8329dec91d2f5dc1ec5f0f`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 04:48:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 11:50:04 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 14:52:46 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 16:13:23 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 02:57:23 GMT
RUN true     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && true     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 02:57:23 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 02:57:23 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b91f841e0071f4f2ef762056db3b592084cc72120e0fa489e432107ac0cf38a`  
		Last Modified: Sat, 19 Dec 2026 04:48:53 GMT  
		Size: 27.0 MB (27004931 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5d91be04e76ff55d2063a4e5af59fcb157a6458da30c59cb1faaca8395841c3`  
		Last Modified: Sat, 19 Dec 2026 11:50:46 GMT  
		Size: 73.3 MB (73299722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:568dde57ac282a29f8a8331a8f0c81bf2188a41589529d946eced1c86ec1b925`  
		Last Modified: Sat, 19 Dec 2026 14:54:15 GMT  
		Size: 232.6 MB (232629364 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d9b56af52b960f37b44aa17d8d6f2f2258f73aadfea7ddb52a035c16cc7432a`  
		Last Modified: Sat, 19 Dec 2026 16:23:04 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a1b07b922bfc753b8395b2a1d3c5028d5cf55cfcc5d24d342f67a143af145ca`  
		Last Modified: Tue, 22 Dec 2026 02:58:19 GMT  
		Size: 16.7 MB (16657036 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c614faf44d2c5fb59e83aed0448b95599e39f1e90026ebe388958e6e609493f`  
		Last Modified: Tue, 22 Dec 2026 02:58:18 GMT  
		Size: 133.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-trixie` - unknown; unknown

```console
$ docker pull perl@sha256:edc2b066bc4202f8cf513e72e9fb8b802b5453ef64dfdd14baaf818b609fe0ae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.5 MB (17504729 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b97be9a72976b36a541bc070c865d9f15ffbb43472480ce6cbea20df6d8cae49`

```dockerfile
```

-	Layers:
	-	`sha256:8b76424f2275668b73dcc33c49adf4837cd04689b43d2b830ab25e1aeeb1c843`  
		Last Modified: Tue, 22 Dec 2026 02:58:19 GMT  
		Size: 17.5 MB (17486220 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cd29a561fa1b86f7fc95809f8b0d948d8b917fec504358329dd24fe4f3617d91`  
		Last Modified: Tue, 22 Dec 2026 02:58:18 GMT  
		Size: 18.5 KB (18509 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-trixie` - linux; riscv64

```console
$ docker pull perl@sha256:2195a15e97d5d400d74ac5c8461c485cc7555a3f78b001ee6a1650014483947b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **485.2 MB (485238886 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c882b1b8209a69c0f3bc9446a5f52991fc5996010b9dd8089d5fcbc4921626a`
-	Default Command: `["perl5.45.5","-de0"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Fri, 27 Nov 2026 01:31:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sun, 29 Nov 2026 14:05:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 05 Dec 2026 12:50:38 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Sat, 05 Dec 2026 15:44:43 GMT
WORKDIR /usr/src/perl
# Sun, 06 Dec 2026 01:30:17 GMT
RUN true     && curl -fL https://cpan.metacpan.org/authors/id/E/EH/EHERMAN/perl-5.45.5.tar.gz -o perl-5.45.5.tar.gz     && echo '43942ec8a80396abe4d688a6abbc27287442a8073e1a563fb70feb74676db131 *perl-5.45.5.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.5.tar.gz -C /usr/src/perl     && rm perl-5.45.5.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-1.96.tar.gz'     && echo 'ab213691685fb2a576c669cbc8d9266f8165a31563ad15b7c4030b94adfc0753 *Net-SSLeay-1.96.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-1.96.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && true     && rm -fr /root/.cpanm /root/Net-SSLeay-1.96* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Sun, 06 Dec 2026 01:30:18 GMT
WORKDIR /usr/src/app
# Sun, 06 Dec 2026 01:30:18 GMT
CMD ["perl5.45.5" "-de0"]
```

-	Layers:
	-	`sha256:7e2a264f16d9da2cf2c29cfb971a35bc9c10b3f0d4b549dcc67cdd18cd01a72c`  
		Last Modified: Tue, 24 Nov 2026 03:55:41 GMT  
		Size: 47.9 MB (47895133 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb165eb7e07c013a4b9d841a7203b137b6a1f04a59aadf7c4ffec67bf25e1168`  
		Last Modified: Fri, 27 Nov 2026 01:32:46 GMT  
		Size: 25.0 MB (24980739 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d10685237f843acf6b79aac581466b2aa4b9344ab3b4974d5d4902611274f2c`  
		Last Modified: Sun, 29 Nov 2026 14:09:04 GMT  
		Size: 66.7 MB (66711939 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a06765c47d4d26fd16ceaf411616502f5d47dc796b2c1b42f6cf0bdc0d9c49d`  
		Last Modified: Sat, 05 Dec 2026 13:07:28 GMT  
		Size: 329.5 MB (329524077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a38fc608bf1a528bd67ab56f685653094d33502962a72306d866206413016a80`  
		Last Modified: Sat, 05 Dec 2026 17:07:42 GMT  
		Size: 133.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a6242e48ff2e06c4a4be7dafcfc581448425ad653671faae76ff2bd44f65b31`  
		Last Modified: Sun, 06 Dec 2026 01:38:54 GMT  
		Size: 16.1 MB (16126734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f43310af8599b501253615c19427b68b10bc50882a40fa388a1abad693242fb9`  
		Last Modified: Sun, 06 Dec 2026 01:38:49 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-trixie` - unknown; unknown

```console
$ docker pull perl@sha256:ba588485c0ad985f0bde20767922375414b30ac74434585b360aab1912f1c865
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17281784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d885f600af3c996a50bd7efcf2645137049e48cb3b4231e714fc722ac0baa0b`

```dockerfile
```

-	Layers:
	-	`sha256:4571f2ce69c304d95cb3aa45dc346cdbdd9f041910c383fdd328dab11bd593f1`  
		Last Modified: Sun, 06 Dec 2026 01:38:54 GMT  
		Size: 17.3 MB (17263270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2d9a6e7ce506b90224c9a5995f6fd9832a3b1a59532a033f3768be82c9ebce57`  
		Last Modified: Sun, 06 Dec 2026 01:38:49 GMT  
		Size: 18.5 KB (18514 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-trixie` - linux; s390x

```console
$ docker pull perl@sha256:ce39632d45e35d44f924d2acbe1b52e74ce47c5025e400c9b2c55f7fa9036338
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **370.5 MB (370468541 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bbd80d571666b6ca5a4427da5f0b661af0887eaba01ed002e1222b24665fdcd`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:21:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:24:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:11:41 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 06:15:30 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 01:26:46 GMT
RUN true     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && true     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 01:26:48 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 01:26:48 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:3d0a3b938dbde42d53c7398f89cef5fd98fb2322448babf9dd2500842137b4b4`  
		Last Modified: Sat, 19 Dec 2026 01:22:08 GMT  
		Size: 49.6 MB (49571706 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d3c226d70393b27f6645bcd4415cb8fb0112c6bf87e83f479d5366bf866df94`  
		Last Modified: Sat, 19 Dec 2026 03:22:15 GMT  
		Size: 26.8 MB (26789314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afa7adef7061ab378d244e9882b0333faebc203ef41594bf8a008770c37d7fa0`  
		Last Modified: Sat, 19 Dec 2026 04:24:38 GMT  
		Size: 68.9 MB (68864385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec48c6f751f7c563e2004e6ff4b3b8fcf79fe43cb3bc7b2bc8c3dfdccea4f5a9`  
		Last Modified: Sat, 19 Dec 2026 05:12:32 GMT  
		Size: 207.9 MB (207948056 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:830986fa747af0d35551a0b29128422a93210a6333f484c34b91ef78f0b0a9d3`  
		Last Modified: Sat, 19 Dec 2026 06:21:53 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8feffa26503149dff721ba8f9c88a0aab2ed65a1e84c40bb834420ee48552951`  
		Last Modified: Tue, 22 Dec 2026 01:27:46 GMT  
		Size: 17.3 MB (17294814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:079760530aa2b8958f2292b26f30f25f68b24c1810ee2cde04c49f20098775a1`  
		Last Modified: Tue, 22 Dec 2026 01:27:45 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-trixie` - unknown; unknown

```console
$ docker pull perl@sha256:a1d3c60a055473c7b4cfe85a5983ee1f032b021da91e79cd7798db4277b52bab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17290130 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:82dc9058a58ce734acd7b73e2a4af6552f67b9df31a6fb24081240f4a9bf2614`

```dockerfile
```

-	Layers:
	-	`sha256:3913f818cc11c7592481392b2a38d7dc851a5002892d1cf7d2844325f2339014`  
		Last Modified: Tue, 22 Dec 2026 01:27:46 GMT  
		Size: 17.3 MB (17271677 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:be1b8aba04a1bf68b5e17a637f8045c655cc803de890c647f77c6c1cb9d97877`  
		Last Modified: Tue, 22 Dec 2026 01:27:45 GMT  
		Size: 18.5 KB (18453 bytes)  
		MIME: application/vnd.in-toto+json
