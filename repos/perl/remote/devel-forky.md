## `perl:devel-forky`

```console
$ docker pull perl@sha256:c7d0ecc9fbb38044f4fbaf2312744780205e6719486335506c4b30db9b79ecda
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

### `perl:devel-forky` - linux; amd64

```console
$ docker pull perl@sha256:01903d9481292775affc1d388351fba311e26324c085bc4ee9df19a07e4984e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **392.1 MB (392098063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3c8fe378ef083e16a0533d85eadc142653d54df73942b4239c8d528f3bf4e59`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:40:50 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:26:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:13 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Tue, 22 Dec 2026 00:55:08 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 00:59:13 GMT
RUN true     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && true     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 00:59:13 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 00:59:13 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:2cab2f559d6a3eeb67c6481aad8aa9d71ff49bc1ee81be5647a0ec7d71b623d0`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 51.1 MB (51091888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed490c30714c9931e2a8fb277da08c3f13414f7cd87b2f46b389c26d5f7b6d3f`  
		Last Modified: Sat, 19 Dec 2026 02:41:00 GMT  
		Size: 28.8 MB (28780945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b481e7e6001646eaa921cee0ad876e53e1cffbf8bae9497c7ee0e3847f53c81`  
		Last Modified: Sat, 19 Dec 2026 03:26:34 GMT  
		Size: 80.6 MB (80586853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ebf7702762bd52ed7a8395815981b7d18e42f6c3113a03d4fc89f97f7d48fee`  
		Last Modified: Sat, 19 Dec 2026 04:15:53 GMT  
		Size: 214.9 MB (214870994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dedea74a6b1990e1ccf237727241c4488f2c21f6172fa7194d4a04a8785ebae1`  
		Last Modified: Tue, 22 Dec 2026 00:59:39 GMT  
		Size: 136.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf8cdff1e8347606aeb740cff7c0ec8b2e2eb568910c2d7d5fc5c34d0d0e71de`  
		Last Modified: Tue, 22 Dec 2026 00:59:39 GMT  
		Size: 16.8 MB (16767114 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1222dcfb77b26fd39de0ee3d0570a0f2cc03f1938b6e2be6d30d6ad36e3350a5`  
		Last Modified: Tue, 22 Dec 2026 00:59:39 GMT  
		Size: 133.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-forky` - unknown; unknown

```console
$ docker pull perl@sha256:616af320d395e0e7f4b3b2e5d2c4ad514c620ecc37b093aaed1a763191c22716
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.2 MB (17249438 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:51ba4cb3b653e636868389ea9ef174fae710488e5a4080dc566fd7035a1feaee`

```dockerfile
```

-	Layers:
	-	`sha256:73cfc5201ff7da3d3ddda56db58b521c1563b4fed571c5e19ee8103a785b503a`  
		Last Modified: Tue, 22 Dec 2026 00:59:40 GMT  
		Size: 17.2 MB (17231871 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4ce764aaf21e6e34e6d2e49ee78fe9b2574a6eae0a03b74c26f34fbf47fc303b`  
		Last Modified: Tue, 22 Dec 2026 00:59:39 GMT  
		Size: 17.6 KB (17567 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-forky` - linux; arm variant v7

```console
$ docker pull perl@sha256:9025651703e33a3b17e980c2ed1bfdca00f721e387a22b65e489f75ce9a44d65
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **325.3 MB (325317659 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c82ed22c3010a9fc919677ebcaf3b96fc6e2a09b32d4c97d84d9e12037c5cd9`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 03:19:10 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:46:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:13:32 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Tue, 22 Dec 2026 01:07:15 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 01:12:56 GMT
RUN true     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && true     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 01:12:56 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 01:12:56 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:7d24d6f4fd86115e4da03ff5e2aef7a7158cd2dbb54e98e35564576e83b70fa9`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 47.0 MB (46976302 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61923a54d391b1f30516f697afeafa8c78393295f5f3bda9a2c663d6ce027d4f`  
		Last Modified: Sat, 19 Dec 2026 03:19:19 GMT  
		Size: 25.8 MB (25814409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbe855d998d722dc8a2a182e06628d1d419e718d4780e6b72d99b94ac80703b3`  
		Last Modified: Sat, 19 Dec 2026 04:46:50 GMT  
		Size: 74.1 MB (74070352 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5863eb5f7c1a1a97e5c019bedcfbe22bf15eab0be273b0c2ac05925af57fec8d`  
		Last Modified: Sat, 19 Dec 2026 05:14:06 GMT  
		Size: 162.6 MB (162629221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68b35da281fe1d461028c06ebce182794c9997a4e9523ec188037922f3903d00`  
		Last Modified: Tue, 22 Dec 2026 01:13:24 GMT  
		Size: 136.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89c2d1fb56c50868dd51187c7027c391eaba3b0faba28b7055c10e1f90af6cea`  
		Last Modified: Tue, 22 Dec 2026 01:13:24 GMT  
		Size: 15.8 MB (15827107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7dfdbface3a495b07cd41396c505b58ae97a290503035c493cbe736036422cbb`  
		Last Modified: Tue, 22 Dec 2026 01:13:24 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-forky` - unknown; unknown

```console
$ docker pull perl@sha256:868a1c9e38399d78869380f6e76d4d4f0c69196de88b54080d177c955ed1d65e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (17023503 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e1d52a11bb07fcf8960226d70028b168f7c91b6f4d2a6efdd100733dca12729`

```dockerfile
```

-	Layers:
	-	`sha256:566e64264cf498b35b384be5d70a8699775e317d1337dc50ce9fcb6e0cbec113`  
		Last Modified: Tue, 22 Dec 2026 01:13:24 GMT  
		Size: 17.0 MB (17005863 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:624692c877fb4ee39426bbb31a5d0f1f166391d8ec58f336fd94dbf8bcafeaf6`  
		Last Modified: Tue, 22 Dec 2026 01:13:23 GMT  
		Size: 17.6 KB (17640 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-forky` - linux; arm64 variant v8

```console
$ docker pull perl@sha256:a7d45320bae34577907c979b9457cabf15cfe0b01c0c005afcbd0ac3e4f29fd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **373.1 MB (373096122 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d51580d4943ee9db3bf539e1cf5c2b2d54fc9ec0007218790764a2b85f4402eb`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:44:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:16:44 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Tue, 22 Dec 2026 00:55:28 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 01:00:03 GMT
RUN true     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && true     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 01:00:03 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 01:00:03 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:c879162ea2af92b7d1398ed6b59d616d73443807eaed17d985d02f99f4e274ab`  
		Last Modified: Sat, 19 Dec 2026 01:17:20 GMT  
		Size: 50.2 MB (50183610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b379ca71c44e75d687c61266cb0c05304451274d39a92898ea8f9421e541495b`  
		Last Modified: Sat, 19 Dec 2026 02:45:07 GMT  
		Size: 27.6 MB (27556729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25d0ccd203c732590da1c989aeeee236ec82f45f83a7762b2784afd232ba1587`  
		Last Modified: Sat, 19 Dec 2026 03:36:29 GMT  
		Size: 79.0 MB (79025999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e9730c7444a66f974fe9b432a715c77c4217772f14c7afbb3916cb895b2827c`  
		Last Modified: Sat, 19 Dec 2026 04:17:25 GMT  
		Size: 199.7 MB (199702271 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e22ea281cc7f691d5993dd1dc31fdea1cdad2752506b3f75a3e78aee2e8375af`  
		Last Modified: Tue, 22 Dec 2026 01:00:28 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebf7d6c209f35e08ac52b1aa2510579639d4657edd32c4bda87822ec372b9599`  
		Last Modified: Tue, 22 Dec 2026 01:00:32 GMT  
		Size: 16.6 MB (16627246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef1b08fa0a6840bd7042634a617dd5f3f8c00566609a0e738d1adaf56212fc39`  
		Last Modified: Tue, 22 Dec 2026 01:00:32 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-forky` - unknown; unknown

```console
$ docker pull perl@sha256:85bc90cfbebb529f9bb1494957c7e0e4188d5062b5d793e7ed9530d16180895f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.4 MB (17352995 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:948c67ff604ee76719f37067427981a32747181c3d9674e21c2c44fb6162f64b`

```dockerfile
```

-	Layers:
	-	`sha256:39025f7f95efdbc2b49e9074e023d8d86a5328e2a2417c123bfc391bff602d51`  
		Last Modified: Tue, 22 Dec 2026 01:00:32 GMT  
		Size: 17.3 MB (17335335 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ad9fe7efd75f0162c7a958764abdafbda0566efee7a90c732634bc25fbdcd43e`  
		Last Modified: Tue, 22 Dec 2026 01:00:31 GMT  
		Size: 17.7 KB (17660 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-forky` - linux; ppc64le

```console
$ docker pull perl@sha256:08b5bf10c4b120a9368c07fbc4c718cb21d296a00bb21b9ee37a59acbe3556e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **392.6 MB (392615347 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df1d2993c6ba3eb797f04b62d26181d4abfe76b81e1d3a76d3f9bb20436c078f`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 04:47:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 11:48:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 14:49:20 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 17:29:28 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 03:07:52 GMT
RUN true     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && true     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 03:07:53 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 03:07:53 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:e5183be5e72b19e5d43747f5975a0258dccac0d98ca02e1a7d1f93f0106f8061`  
		Last Modified: Sat, 19 Dec 2026 01:15:53 GMT  
		Size: 55.7 MB (55659708 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ddf0bfb3641759cfe1b585cd5c0d7adbb1b8a629422f7d5083cf06ca1e653850`  
		Last Modified: Sat, 19 Dec 2026 04:47:57 GMT  
		Size: 30.7 MB (30704753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e0b3b767a7f499658be8db255b70589ed6836b6b45a2313ddd9d2461175821a`  
		Last Modified: Sat, 19 Dec 2026 11:49:26 GMT  
		Size: 86.4 MB (86384151 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea6cc76c25bb2bbd72061d81da3b99660077de01562844fb0e395a99c0beaac0`  
		Last Modified: Sat, 19 Dec 2026 14:50:51 GMT  
		Size: 203.2 MB (203172431 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:237993bf63b99e37963d6fb3360345a24e2206586c23d8a8bec94cd33bc66c28`  
		Last Modified: Sat, 19 Dec 2026 17:39:53 GMT  
		Size: 134.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:037e5085b44753c3b37cea283e53954bc9d9fec86b91be86fb0722b3d2dc72dd`  
		Last Modified: Tue, 22 Dec 2026 03:09:02 GMT  
		Size: 16.7 MB (16694037 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf59dd9d4d52e4d22c1fa5318165e1df417ae513029806318ee0a090bcba443b`  
		Last Modified: Tue, 22 Dec 2026 03:09:01 GMT  
		Size: 133.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-forky` - unknown; unknown

```console
$ docker pull perl@sha256:b4510e0a3ce2628193bc9c5ff1b6ac89d83099dcb873f91859a3b4a2cf02dfd0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.2 MB (17248797 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aaa97d86200ae71323abe3d6f50062b21f906f4b46ddefe4b2dba8450161dd14`

```dockerfile
```

-	Layers:
	-	`sha256:70a1ebbda0619eb4a5ce2125d76e5412781ea716423a081cc3d1cf1d1c8f200a`  
		Last Modified: Tue, 22 Dec 2026 03:09:02 GMT  
		Size: 17.2 MB (17231191 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6be90d5831e9e00b3393e6fc67f7a5f2b50bd1ca1557019aa43c2ef21b563588`  
		Last Modified: Tue, 22 Dec 2026 03:09:01 GMT  
		Size: 17.6 KB (17606 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-forky` - linux; riscv64

```console
$ docker pull perl@sha256:41b24df5aaf16d3153b7b2b05f525584199e213365a9795a1abfddadb538d913
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **538.5 MB (538510505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a00b4c319e9c084e90f7fe5b49d4cdb50460e3306bdddccbf76f35a4822cd4c`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'forky' '@1797552000'
# Tue, 22 Dec 2026 22:51:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Thu, 24 Dec 2026 11:20:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 26 Dec 2026 21:21:23 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Sun, 27 Dec 2026 13:50:58 GMT
WORKDIR /usr/src/perl
# Sun, 27 Dec 2026 23:44:47 GMT
RUN true     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && true     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Sun, 27 Dec 2026 23:44:47 GMT
WORKDIR /usr/src/app
# Sun, 27 Dec 2026 23:44:47 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:f0e16e429482db6f54c0d2f1c2172e094540f6af9bf9c064cd052b3ef5e591b8`  
		Last Modified: Sun, 20 Dec 2026 18:50:46 GMT  
		Size: 48.3 MB (48328257 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:482ad6d021484595c8cacc90381346c688fcd6fd2e401abc49162d8b66448d42`  
		Last Modified: Tue, 22 Dec 2026 22:52:51 GMT  
		Size: 27.7 MB (27713046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86fca92b4aef6c35b5af4be82c8a17db30ae4249e93d5dcbbe921fb84257bc00`  
		Last Modified: Thu, 24 Dec 2026 11:25:02 GMT  
		Size: 78.8 MB (78792710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec0376d6526820547e42b1c52f0b5be341a48ce4663bc7b2f7f428856a03f74d`  
		Last Modified: Sat, 26 Dec 2026 21:39:51 GMT  
		Size: 367.5 MB (367512272 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df13e3f026f43170e06f9617ca05ced6fc22acacf7e62d9619ede817ad55a205`  
		Last Modified: Sun, 27 Dec 2026 15:26:35 GMT  
		Size: 136.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bdb5fda6c6642e73e906df6f5b122aec621127843172b4fccc4850db39f80b7`  
		Last Modified: Sun, 27 Dec 2026 23:55:36 GMT  
		Size: 16.2 MB (16163952 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bada6ccd650a43ed4d4aaf013fc0eb245dd7e60ef5b7ca80a385388e04179ce1`  
		Last Modified: Sun, 27 Dec 2026 23:55:31 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-forky` - unknown; unknown

```console
$ docker pull perl@sha256:7a18137d9b08f787fc974e3c9516aeb9fca7df36b5026fd3cffc3364b6f51184
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17323922 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cebb802a83f0d70326375fe02ccc5525e8ff4557af0db370b2196a016180a8b3`

```dockerfile
```

-	Layers:
	-	`sha256:37d2092fdc71dd3a244a092bed6ce2fc4b1dfe87aefa4597dab32e18d968484c`  
		Last Modified: Sun, 27 Dec 2026 23:55:36 GMT  
		Size: 17.3 MB (17306316 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7d3be02de290b1d85768a8aa85ae67f9dbf5ea297bcaf33ffad267c3eec7c10b`  
		Last Modified: Sun, 27 Dec 2026 23:55:31 GMT  
		Size: 17.6 KB (17606 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-forky` - linux; s390x

```console
$ docker pull perl@sha256:f08a1e0cdc18d715a6b3a8bea7556571e61e161981210aa0702ffd7601eaab8d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **358.0 MB (358001176 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:286bbc5e3e6eab7ee65120fa5b00b3a9bd2c02afe1f9a76dac3858cd4f9a8718`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 03:21:27 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:23:47 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:11:44 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 06:23:04 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 01:30:32 GMT
RUN true     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && true     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 01:30:33 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 01:30:33 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:29658e6e5dc61d7d5fb7280362ce86133b2d0a1edfd621630ec249e73eb53c35`  
		Last Modified: Sat, 19 Dec 2026 01:15:30 GMT  
		Size: 50.1 MB (50094852 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:876f78f76f34b7b739df4de9b42b105e222c3d7f03ec0a83bf77274c4e4ef53b`  
		Last Modified: Sat, 19 Dec 2026 03:21:41 GMT  
		Size: 27.9 MB (27948927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0881848a826dc91e602807b19a27498ba99b74e74836082dbb0f6405d2435a4f`  
		Last Modified: Sat, 19 Dec 2026 04:24:23 GMT  
		Size: 80.3 MB (80298592 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b81e295f2535645f01542e32af8e7708fa0933077d120cd92304c9999e03931`  
		Last Modified: Sat, 19 Dec 2026 05:12:34 GMT  
		Size: 182.4 MB (182379446 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cacdb1c6081101c25e57b8b7972c7d6a403832bd883e88d2d323e36cb8a475d4`  
		Last Modified: Sat, 19 Dec 2026 06:29:52 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93897be8f16dfa771925860d5e909b2778edaeaed873d636980eed234d1121d9`  
		Last Modified: Tue, 22 Dec 2026 01:31:37 GMT  
		Size: 17.3 MB (17279092 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e724eff386156bbd8acccffeec0b9ee9727a12e6e8398b973a28294f87955f20`  
		Last Modified: Tue, 22 Dec 2026 01:31:36 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-forky` - unknown; unknown

```console
$ docker pull perl@sha256:11ae6348ea7bf04ad5744abffcbf15f38715b4b2663572bd68ef0ae16be38c9e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (17048366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3bdeee34951fea2c4b58a457b924f06068bf9c2c9d9427a1cdf7ecf9cc8f9f26`

```dockerfile
```

-	Layers:
	-	`sha256:1060f6498fc65e458df2043f4146bee939596efdaed4972ab7a69723bd7f2758`  
		Last Modified: Tue, 22 Dec 2026 01:31:37 GMT  
		Size: 17.0 MB (17030798 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62bd21f29ba66ce3c51431ade3ad5be846998d5e376b625ab9b244d39d3cc18f`  
		Last Modified: Tue, 22 Dec 2026 01:31:36 GMT  
		Size: 17.6 KB (17568 bytes)  
		MIME: application/vnd.in-toto+json
