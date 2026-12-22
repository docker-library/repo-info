## `perl:devel-slim-forky`

```console
$ docker pull perl@sha256:6002d3e7caba4b0f64d090e305dfbfce302b9b8e85fcd816f021ae4f9c8e70b7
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
$ docker pull perl@sha256:da852b070097827b8993d9c14bfa0c2a8dd2902c2157799aedb1e7b2690b956e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.0 MB (64959869 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91e6fff1fac41effc12e2704077b449e86e3ab429d52caf56e3216418a0ea242`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'forky' '@1797552000'
# Tue, 22 Dec 2026 00:55:22 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 01:00:13 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 01:00:13 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 01:00:13 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:eb7c34be919fdf2bf8716fadec96ffcfc9393756591b0351c393bbb65faaf5fc`  
		Last Modified: Sat, 19 Dec 2026 01:16:37 GMT  
		Size: 31.7 MB (31699674 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e22ea281cc7f691d5993dd1dc31fdea1cdad2752506b3f75a3e78aee2e8375af`  
		Last Modified: Tue, 22 Dec 2026 01:00:28 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e205c1edfc7dfc8cbd62851d17ed4fc28ea357d06caf3b8c98eb33eaa775d433`  
		Last Modified: Tue, 22 Dec 2026 01:00:29 GMT  
		Size: 33.3 MB (33259928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b24fc347116a6bf2359d935c2af03fcdd3ad4d9fabe5fd4adb2af7ae02e3d3c`  
		Last Modified: Tue, 22 Dec 2026 01:00:28 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-forky` - unknown; unknown

```console
$ docker pull perl@sha256:e7aecc586eb2e0c20f6d722b55bb1005e523e049628389613e0d049405cd7c36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4091817 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3b32b21d864f4af271df7c370a55e2467cbc8faaa6281acce1451e12f80eb25`

```dockerfile
```

-	Layers:
	-	`sha256:ed1266befb5dc0f337fbea988a844df74ac7436609cdf47f781eb40b288fb703`  
		Last Modified: Tue, 22 Dec 2026 01:00:28 GMT  
		Size: 4.1 MB (4073610 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:06799aeaaf0acf9c25f2fd2420d14ac7597985578f5bfbd064ede9519ed1284d`  
		Last Modified: Tue, 22 Dec 2026 01:00:28 GMT  
		Size: 18.2 KB (18207 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-slim-forky` - linux; arm variant v7

```console
$ docker pull perl@sha256:35e09390a22dec8cac17ce6c8f90f2d5a1e48b4aa7f0259767c263bf51d42b92
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.7 MB (56650682 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcddb03b6d8fe866bd79a23f93104348d57c57c67f4d919f6314993129a1dd68`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'forky' '@1797552000'
# Tue, 22 Dec 2026 01:09:26 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 01:15:21 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 01:15:21 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 01:15:21 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:5422d7346ea00e0a8187fa5016a5569fbf74966a7bbc2184bb6aa9ce65b29830`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 27.6 MB (27590197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7452b4ad9de15700561639e2c811fc9935d875d8ed3172d2b020aa157c453d3e`  
		Last Modified: Tue, 22 Dec 2026 01:15:36 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ac93e77f81ea9c06115024b1f9f21b97358c8f3fc5c130ec53e6d6ac71ed178`  
		Last Modified: Tue, 22 Dec 2026 01:15:37 GMT  
		Size: 29.1 MB (29060219 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20618cfe78ae6a6c090213b832074ed4d3a4409d54f4c52f2ba42de427126602`  
		Last Modified: Tue, 22 Dec 2026 01:15:36 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-forky` - unknown; unknown

```console
$ docker pull perl@sha256:3644ae768886f2b673dc776f39623f5a1affabf64bc17952af9d349f882381aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4084307 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10c29b72865bd1ee2857a09269aa5a7b206fb6681c39668eda4e5e172f3c3a03`

```dockerfile
```

-	Layers:
	-	`sha256:6cb4e07e6c0c0334cda911d69c135636a6276f0434131a457a1c8b5bb09ec557`  
		Last Modified: Tue, 22 Dec 2026 01:15:36 GMT  
		Size: 4.1 MB (4066029 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b46ef2c7254f4e01d962011d404b7565b61f5ce4f2492ea5d4a730526ad6ffd9`  
		Last Modified: Tue, 22 Dec 2026 01:15:36 GMT  
		Size: 18.3 KB (18278 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:devel-slim-forky` - linux; arm64 variant v8

```console
$ docker pull perl@sha256:fe66ea7361cf325bc8988006dc8121e91cf4da8de8f34a6d9bd4bbcb7aeb578d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.2 MB (63180577 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d461941ee51a0da4f20ae230783ce03db0b6086b4f27371209f6c164125d8774`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'forky' '@1797552000'
# Tue, 22 Dec 2026 00:55:53 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 01:00:43 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 01:00:43 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 01:00:43 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:95fbf5c65486d96b3035c28a9de94f4ce65eacbb6a032fe8e26d78a01bcc85d5`  
		Last Modified: Sat, 19 Dec 2026 01:16:16 GMT  
		Size: 30.8 MB (30796134 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d5bd5fa42100ae2520b230b026e18c189c1fcef80b885b6ed6d1d411ef560b8`  
		Last Modified: Tue, 22 Dec 2026 01:00:59 GMT  
		Size: 136.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0014c3fc31d9b50aab929e64a1f468855878c1643cd3f21af6803307adef8737`  
		Last Modified: Tue, 22 Dec 2026 01:01:00 GMT  
		Size: 32.4 MB (32384175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e87df7900873da1f281bc9bc4d9f79ae727882853ee1c32530a972f5cb640aa`  
		Last Modified: Tue, 22 Dec 2026 01:01:00 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-forky` - unknown; unknown

```console
$ docker pull perl@sha256:04b6d4c6569813ad6b8e6d8fb02f53562aeb2011fa80e98e13e187ddf81cdf1a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4087191 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c49bbf7f7880280928afa4873bdcf715f5bf8c8a1b09f9d85f082a8114fa6961`

```dockerfile
```

-	Layers:
	-	`sha256:bd371cbba6bb805358f425aa7c838b2bfd9ac052291f9dd0468837c32a8597cb`  
		Last Modified: Tue, 22 Dec 2026 01:00:59 GMT  
		Size: 4.1 MB (4068893 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:72e30621e7fc39d280b0e81bd6216fda99f2910dbc1aa5ed60f6b45dadeb6028`  
		Last Modified: Tue, 22 Dec 2026 01:00:59 GMT  
		Size: 18.3 KB (18298 bytes)  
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
$ docker pull perl@sha256:1aefb0b17bd5659b30b2938d73afb1c1fa70e5f5eb5e12c856a72cb0633f92c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.9 MB (62932407 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50380df9cd506278ea06659b4a66987e30f11655c35864b04293868ae91cf737`
-	Default Command: `["perl5.45.6","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 03:44:22 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 01:36:20 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/C/CO/CORION/perl-5.45.6.tar.gz -o perl-5.45.6.tar.gz     && echo 'b26065040d58bc4edd724b77b779bb85eb7cbaca2b2ac0ec8ebbad6c41dd3141 *perl-5.45.6.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.45.6.tar.gz -C /usr/src/perl     && rm perl-5.45.6.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local -Dusedevel -Dversiononly=undef -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 01:36:21 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 01:36:21 GMT
CMD ["perl5.45.6" "-de0"]
```

-	Layers:
	-	`sha256:71132e01fe43bf12dbf8537141c9ef3b5a31d4ac33e3c075da7dcd8fa21be738`  
		Last Modified: Sat, 19 Dec 2026 01:15:29 GMT  
		Size: 30.7 MB (30699870 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:810c32fbaead42a9864965db363d0f9bc69a43aecf665d4369d4e334fda426b8`  
		Last Modified: Sat, 19 Dec 2026 03:53:06 GMT  
		Size: 134.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7e59f8c3a8a52918a99fa85225f944a9791ebbf579c1a74712cf33f7c477374`  
		Last Modified: Tue, 22 Dec 2026 01:37:02 GMT  
		Size: 32.2 MB (32232271 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccc1b51c6af2faef1fd454d960d1f8879f8a801b36dd957bc3a00ccc132d1057`  
		Last Modified: Tue, 22 Dec 2026 01:36:56 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:devel-slim-forky` - unknown; unknown

```console
$ docker pull perl@sha256:8806c55475c19f396fc6f64ae6a0476c4c98b4a165fc80b14a135b4805dea81a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4084076 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5612d893a267bbe3692e2cf59326066763c8603508dfcd906538b9327d1d7e2`

```dockerfile
```

-	Layers:
	-	`sha256:457ba0980c4db1af7331cf98ed257dd57a29f488a71216f9ed1233c8647fdb06`  
		Last Modified: Tue, 22 Dec 2026 01:36:57 GMT  
		Size: 4.1 MB (4065869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3943096d9146cc2bb9e8ab8e498a94d4be705433bad3ab291ccbd0bc5e3326bd`  
		Last Modified: Tue, 22 Dec 2026 01:36:56 GMT  
		Size: 18.2 KB (18207 bytes)  
		MIME: application/vnd.in-toto+json
