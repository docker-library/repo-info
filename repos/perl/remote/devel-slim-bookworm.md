## `perl:devel-slim-bookworm`

```console
$ docker pull perl@sha256:1b7fe0d8b92f4714a112c2ba244f0780e277af01b548fa9252d9aa90cbddc1bd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 10
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `perl:devel-slim-bookworm` - linux; amd64

```console
$ docker pull perl@sha256:e3f5523cb6ee13a9c7645e503632fc9a65b1c8d6f2a709692154dc3cfad3610c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.1 MB (59058235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4080defd08566e9973c3e77e99d6e2311abdf800cb9c6cdc01de0da9a2b104b1`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Tue, 22 Dec 2026 00:55:00 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 00:59:35 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 00:59:35 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 00:59:35 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36c3120fce4111e9f183c944c24e902b2f82ffd45de6bc8e6c720d863fce4bef`  
		Last Modified: Tue, 22 Dec 2026 00:59:48 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e65e1232d380975ac92a5c316b9fdac949cbbe3787d497241a524534e5a09ce1`  
		Last Modified: Tue, 22 Dec 2026 00:59:49 GMT  
		Size: 30.8 MB (30804184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dffda8772f64c34809973db3bef465ab2bbc5e4ab894087064f0e108363e8d64`  
		Last Modified: Tue, 22 Dec 2026 00:59:48 GMT  
		Size: 133.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-bookworm` - unknown; unknown

```console
$ docker pull perl@sha256:638130b99a922690eabac712c2d27f8e59aed2c12c87d33f79b13610ec521bcd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (3981035 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4af9517c1b9878c448e6659d6660c181899b772c9f0b8e602460d8f834c48fa6`

```dockerfile
```

-	Layers:
	-	`sha256:f92176296b981cd8f6bd19325505d9cc734c5556ed52c3d61c3a14aeb63a90fb`  
		Last Modified: Tue, 22 Dec 2026 00:59:49 GMT  
		Size: 4.0 MB (3962797 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2b89e839dbd7184d07523f93f9000581397b810655836e9efa0814ed169662a6`  
		Last Modified: Tue, 22 Dec 2026 00:59:48 GMT  
		Size: 18.2 KB (18238 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-slim-bookworm` - linux; arm variant v7

```console
$ docker pull perl@sha256:29445f75aefcaee43647ff39cd720e2aa367779c6301540d8c15651cc7d9a0f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.9 MB (50930778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a760ec17bc9500631b219f12aefbc18e68f3a007ed934f5b0e89e3fa7fd36052`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Tue, 22 Dec 2026 01:08:51 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 01:14:45 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 01:14:45 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 01:14:45 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfe6fb9ab02e7fa98f081077a483b1c990e2e53c70e01774cbd7a636cb020ea3`  
		Last Modified: Tue, 22 Dec 2026 01:14:59 GMT  
		Size: 136.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e94598d39684c18b7f119f9d33cf972e6e2517a26ce4487ae104150beb26ebd8`  
		Last Modified: Tue, 22 Dec 2026 01:15:00 GMT  
		Size: 27.0 MB (26965162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68aeb951f762e178825b64096bf4266e356a93d00efc46a680a375ec518bfd48`  
		Last Modified: Tue, 22 Dec 2026 01:14:59 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-bookworm` - unknown; unknown

```console
$ docker pull perl@sha256:d20749a0fd0937712d407d0d97121b43022ffdbe6361f142b7f8b3d2bafd9c43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (3951186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f4dd58223baed1871fca92b8c01850a3057dc52379becc0b6749a7b8c5e8d7b1`

```dockerfile
```

-	Layers:
	-	`sha256:a7bf49a94b5e09350c2dec45dd1c16b5a516176f61ea27e1a276406e80a28a72`  
		Last Modified: Tue, 22 Dec 2026 01:14:59 GMT  
		Size: 3.9 MB (3932876 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:144f5815f8b7e0e046caf5e8689b5bc264db815fa880caaf23bdab8159827824`  
		Last Modified: Tue, 22 Dec 2026 01:14:59 GMT  
		Size: 18.3 KB (18310 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-slim-bookworm` - linux; arm64 variant v8

```console
$ docker pull perl@sha256:5d7755532c2e1a7671b3e26e05ddb8eec4d20d501bc2c74642ef61084dfbe53c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **57.8 MB (57810380 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac848697528f11e98f711b32efc2a9a5c1f42ca6fb181489c04b4e63131329d1`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Tue, 22 Dec 2026 00:49:50 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 01:00:28 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 01:00:28 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 01:00:28 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abea704e43285dcdf6a24624e80dfd6ee397a56041f05fc6305fae2b4757cf9e`  
		Last Modified: Tue, 22 Dec 2026 00:55:14 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd63e2b0acaca210c0b4f0bd7de75fdfe752d83892789fb0bcd1d6878857077d`  
		Last Modified: Tue, 22 Dec 2026 01:00:43 GMT  
		Size: 29.7 MB (29655999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4501c0a41c3428bae701dac1fc2b67f06f163fe302368b1e2d51910e8a882de`  
		Last Modified: Tue, 22 Dec 2026 01:00:42 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-bookworm` - unknown; unknown

```console
$ docker pull perl@sha256:a9e04b77de0c8e7b39fd038572c0e7c0a2653bfc0ec7d804d443b04d2d4c7583
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (3952365 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b740b7a13e073712e4f5dcaa1a19f72fd48d7ec10c71465bc57ac9b21e70ce29`

```dockerfile
```

-	Layers:
	-	`sha256:3dd7cb8c9e24b65ed2fc344d55f4258cf9759af3c272be07906ab9b46fe89683`  
		Last Modified: Tue, 22 Dec 2026 01:00:42 GMT  
		Size: 3.9 MB (3934035 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b9bb0be4f809e3d74d768b466d0db3d3921dbab2f2241a4b365c84c6de495dad`  
		Last Modified: Tue, 22 Dec 2026 01:00:42 GMT  
		Size: 18.3 KB (18330 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-slim-bookworm` - linux; 386

```console
$ docker pull perl@sha256:e8b61f4d6691bc2b585cd5b9a2d9632e00512bc5fc05fd8e82386658662d8b5a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.2 MB (59178190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d9c20f23d848e1b022d70c55e3fc79b9d6a24df8e8ee36b98b5a06cd3a6026d`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Tue, 22 Dec 2026 00:41:04 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 00:51:52 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 00:51:52 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 00:51:52 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31cc32d0658c5efa3297102625c44f40ee393377bd1f4738b6dc85b12b719795`  
		Last Modified: Tue, 22 Dec 2026 00:46:26 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96c34e1896147cc3b143c8391009d860897fd435a1c71c0f578e544e561162ce`  
		Last Modified: Tue, 22 Dec 2026 00:52:07 GMT  
		Size: 29.9 MB (29935406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec96c387e176d6f06b04c5af5e2fcdada1526f043f4f627b54eb4474e18c49be`  
		Last Modified: Tue, 22 Dec 2026 00:52:06 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-bookworm` - unknown; unknown

```console
$ docker pull perl@sha256:4f9cd1094f976afaaf742c5488bc733021f6f12517d3b7b3525b0f26e2223fc1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (3974830 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:970ae3cdb4b10882a403c61a5505fb0bc7819c5d5285cc82f136508950b8beec`

```dockerfile
```

-	Layers:
	-	`sha256:3f32d8f52291bd6ddc217c235d05862488660e277669ff89bae09dffa2685cbc`  
		Last Modified: Tue, 22 Dec 2026 00:52:06 GMT  
		Size: 4.0 MB (3956619 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c656c7c198fcc64ba9c4a3f8a5f54408b12dbab7f7892048deaeef7ae6f36cd0`  
		Last Modified: Tue, 22 Dec 2026 00:52:06 GMT  
		Size: 18.2 KB (18211 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-slim-bookworm` - linux; ppc64le

```console
$ docker pull perl@sha256:b11e0bd8694af3641a96f920dea0df21e7382389520e95c3080552c08e97f4fa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.7 MB (63664460 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dcd8fa2fd87b3b60c87a18d62283833f789d85f9bace1ec21e1376c0c3249339`
-	Default Command: `["perl5.45.5","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 05:05:02 GMT
WORKDIR /usr/src/perl
# Sat, 19 Dec 2026 06:14:00 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/E/EH/EHERMAN/perl-5.45.5.tar.gz -o perl-5.45.5.tar.gz     && echo '43942ec8a80396abe4d688a6abbc27287442a8073e1a563fb70feb74676db131 *perl-5.45.5.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.5.tar.gz -C /usr/src/perl     && rm perl-5.45.5.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-1.96.tar.gz'     && echo 'ab213691685fb2a576c669cbc8d9266f8165a31563ad15b7c4030b94adfc0753 *Net-SSLeay-1.96.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-1.96.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-1.96* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Sat, 19 Dec 2026 06:14:00 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 06:14:00 GMT
CMD ["perl5.45.5" "-de0"]
```

-	Layers:
	-	`sha256:fbd221c38139283867b43213e565333d03e80e13ea06e98d50f7efdac0381ae6`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 32.1 MB (32087386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7868189b0da592f4d73ab1d10b5cbcc2eaf5b0186c60b32419dcc621ad334ec8`  
		Last Modified: Sat, 19 Dec 2026 05:15:10 GMT  
		Size: 134.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:220ff5376c9e0eed6b6a5f0f97fb659e5d0aeefe0b4f5d8ab4209f50b9a0a99b`  
		Last Modified: Sat, 19 Dec 2026 06:14:32 GMT  
		Size: 31.6 MB (31576809 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb65b37bb913ba803275fd22b3b8a4a42742553b6ed8aa4767a3876528b620df`  
		Last Modified: Sat, 19 Dec 2026 06:14:31 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-bookworm` - unknown; unknown

```console
$ docker pull perl@sha256:23ba9844bc758fdf3df76d89b3b052dc7238a4bf2fc6d238a176673fd39a3667
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (3967243 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:97817f86de9b2df3ccea50ce8785d12f7f79f3d1df2c0f3d5a216ce2e3987eca`

```dockerfile
```

-	Layers:
	-	`sha256:ca599cb8c5db72d9655fe9fa4a32aee2484bf2d42be4fb3181e6c8b6d4fd1880`  
		Last Modified: Sat, 19 Dec 2026 06:14:31 GMT  
		Size: 3.9 MB (3948966 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0649227360eaf7d2780191a3b11c9a142a8e668e7d028eff1e646962a583cdb4`  
		Last Modified: Sat, 19 Dec 2026 06:14:31 GMT  
		Size: 18.3 KB (18277 bytes)  
		MIME: application/vnd.in-toto+json
