## `perl:stable-slim-trixie`

```console
$ docker pull perl@sha256:0b631838cb022354bd2409f1a655323d83386bbc5200f32d6f9da806e22d5c52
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

### `perl:stable-slim-trixie` - linux; amd64

```console
$ docker pull perl@sha256:8b8aaee785fb99f34b48301c76d35d25b860a92ca5b9d89fb861b21956b76ff0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.1 MB (62103133 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c51a90477cb7cf69313d22bfe73f595731374177d485a9299ea204cf181b45c6`
-	Default Command: `["perl5.44.0","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 00:44:14 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 00:49:02 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/L/LE/LEONT/perl-5.44.0.tar.gz -o perl-5.44.0.tar.gz     && echo '3b855066b92491cb40e86affb1ca57d1a388aa43e51b91c7806a32c2f65f96c3 *perl-5.44.0.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.44.0.tar.gz -C /usr/src/perl     && rm perl-5.44.0.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local  -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 00:49:02 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 00:49:02 GMT
CMD ["perl5.44.0" "-de0"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf2204285aa09e95aa3ec2b03d1b67ad49f3fb67826f9e5b17fd0651ae4b0933`  
		Last Modified: Tue, 22 Dec 2026 00:49:17 GMT  
		Size: 136.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3219375b09a42949f3ce66480dabaa752424906f2cf538af3671e9cf965fa4bc`  
		Last Modified: Tue, 22 Dec 2026 00:49:17 GMT  
		Size: 32.2 MB (32173049 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8128d415234d9c1fbbc5624f3168da4dfa2cef302b42490c423f8d3b4cf4d352`  
		Last Modified: Tue, 22 Dec 2026 00:49:17 GMT  
		Size: 133.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:stable-slim-trixie` - unknown; unknown

```console
$ docker pull perl@sha256:e8d963e359a88f20f7eb036f5eb05730b8c1ac397245d3e73bce5363b435a711
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4053715 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e54f5262e4e938aa63357b3ac495c9e87a84e3af6af8f4059256ac39e24e4fe`

```dockerfile
```

-	Layers:
	-	`sha256:a9fcf5d5b89e1a0eaa6dda11f7c70859969624ef2b27bd13c3d6045e8927d712`  
		Last Modified: Tue, 22 Dec 2026 00:49:17 GMT  
		Size: 4.0 MB (4033464 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:977589b4dd914fdfab195aa2bae56a5282f7b0b5857398185e7fecd5005d52d7`  
		Last Modified: Tue, 22 Dec 2026 00:49:17 GMT  
		Size: 20.3 KB (20251 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:stable-slim-trixie` - linux; arm variant v5

```console
$ docker pull perl@sha256:6fa78eecd85e43e15e773136416f2e5c2e077206c163a008e6d19f283f8aa589
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **57.5 MB (57512631 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd72ccc8891d81479cb968ded42c2df916bbd67fa96929169bf5b704b06cf403`
-	Default Command: `["perl5.44.0","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 00:44:21 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 00:50:00 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/L/LE/LEONT/perl-5.44.0.tar.gz -o perl-5.44.0.tar.gz     && echo '3b855066b92491cb40e86affb1ca57d1a388aa43e51b91c7806a32c2f65f96c3 *perl-5.44.0.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.44.0.tar.gz -C /usr/src/perl     && rm perl-5.44.0.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local  -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 00:50:00 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 00:50:00 GMT
CMD ["perl5.44.0" "-de0"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e17e5bb6596718138e50f398ea32bb6b4faf4d07785ff19280f737133ad41c1`  
		Last Modified: Tue, 22 Dec 2026 00:50:14 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72e0cad83a9a40c08e3e5146b4774a43cab9f4ef737adb3d6129c2982634ee4a`  
		Last Modified: Tue, 22 Dec 2026 00:50:15 GMT  
		Size: 29.4 MB (29415967 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:705e8c165359a2287196f86e4b3817147bf5418d993d0c53c8c38b006dd2e651`  
		Last Modified: Tue, 22 Dec 2026 00:50:14 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:stable-slim-trixie` - unknown; unknown

```console
$ docker pull perl@sha256:16d534373ead36a1c162572ac07e171d4a24155cdbe7104129ea0cd96666a3e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4048382 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9006f7ff2d0ab447715c89b2b30306464c444f832978d3b6309110b5db21fd5`

```dockerfile
```

-	Layers:
	-	`sha256:7fc376f2a90299f0d27ef1311aa2a5293222d79edd4f93eb180035c33b6c445f`  
		Last Modified: Tue, 22 Dec 2026 00:50:14 GMT  
		Size: 4.0 MB (4028003 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:175a283c910f1f4db5a58f7548ea2d4125bfd50ce11ca645a39a96c5bb9f156a`  
		Last Modified: Tue, 22 Dec 2026 00:50:14 GMT  
		Size: 20.4 KB (20379 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:stable-slim-trixie` - linux; arm variant v7

```console
$ docker pull perl@sha256:dbc0eccb3bbb5000cb65e8ae793e048de3f25b5897c744fe03742e521851cc38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.8 MB (54828420 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c25c2e7a56926a6bb8edd1ab483c1918a7d207f5afa899caa7e82b02e45dc6d`
-	Default Command: `["perl5.44.0","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 00:45:37 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 00:51:16 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/L/LE/LEONT/perl-5.44.0.tar.gz -o perl-5.44.0.tar.gz     && echo '3b855066b92491cb40e86affb1ca57d1a388aa43e51b91c7806a32c2f65f96c3 *perl-5.44.0.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.44.0.tar.gz -C /usr/src/perl     && rm perl-5.44.0.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local  -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 00:51:16 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 00:51:16 GMT
CMD ["perl5.44.0" "-de0"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f7929b7322d812d42e0e5f573d73840671ad455676ab590040409d501486df6`  
		Last Modified: Tue, 22 Dec 2026 00:51:31 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b8b3fb08beb8a84ac96ad2a2c25f00566af2776d4c285423e3d0030414b0644`  
		Last Modified: Tue, 22 Dec 2026 00:51:32 GMT  
		Size: 28.5 MB (28479413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37c986d6b111ee291cf1c84b068ede0a97900dc12f12981534fc75010d9fd978`  
		Last Modified: Tue, 22 Dec 2026 00:51:31 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:stable-slim-trixie` - unknown; unknown

```console
$ docker pull perl@sha256:3a041df6c1b6825907ae43e2d861ed8488d5ef374bbb442abed5151d95aa9057
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4046114 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d733565f58ad8e806aa7be58394098198ad3b23498ca7d6d328902d5ac9f337`

```dockerfile
```

-	Layers:
	-	`sha256:c648d675513aa8644fc1df4e9713f9918b1f46d4a41c6ddf23f327f3ab246b23`  
		Last Modified: Tue, 22 Dec 2026 00:51:32 GMT  
		Size: 4.0 MB (4025735 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a1bffbc4135e487209baad7c4cc6fbffc897819d85cfa26e77178f16f9d0d5db`  
		Last Modified: Tue, 22 Dec 2026 00:51:31 GMT  
		Size: 20.4 KB (20379 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:stable-slim-trixie` - linux; arm64 variant v8

```console
$ docker pull perl@sha256:ac0d8c5f55040d613502fea5ec918666966acc79c77d3d8d4443a45db7944dcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.1 MB (62128873 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:24c992d2adb278a64c1e20f65349f975a10dc0dc88fba66a0a0ff49ac3c2ac7b`
-	Default Command: `["perl5.44.0","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 00:43:53 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 00:48:49 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/L/LE/LEONT/perl-5.44.0.tar.gz -o perl-5.44.0.tar.gz     && echo '3b855066b92491cb40e86affb1ca57d1a388aa43e51b91c7806a32c2f65f96c3 *perl-5.44.0.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.44.0.tar.gz -C /usr/src/perl     && rm perl-5.44.0.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local  -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 00:48:49 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 00:48:49 GMT
CMD ["perl5.44.0" "-de0"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05c6074832da8cfdc3ced3a9c40098bb244e7f36875b73278981c933e4b2dc22`  
		Last Modified: Tue, 22 Dec 2026 00:49:05 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d4012ea8f0261397edf901934b4bffea4496300b636bda24a540d73cac640b2`  
		Last Modified: Tue, 22 Dec 2026 00:49:06 GMT  
		Size: 31.8 MB (31844314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:699bf8265f2e286516169fd55223f9981c449e00685646359fd46fa42a18e7ad`  
		Last Modified: Tue, 22 Dec 2026 00:49:05 GMT  
		Size: 133.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:stable-slim-trixie` - unknown; unknown

```console
$ docker pull perl@sha256:7073612e6611603867ce56529ff114fa9b726565e3903c8243e9192a62f18290
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4049092 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38fcd93b408b4d12119ad0df73124918717ce1b9c3c467a96b1f4c48872c35a8`

```dockerfile
```

-	Layers:
	-	`sha256:e29709bb9dfcd4b6961bf02b25e82e9d7f4f59dabb411d121f14b819ab337d54`  
		Last Modified: Tue, 22 Dec 2026 00:49:05 GMT  
		Size: 4.0 MB (4028665 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:583b3954855dd8de857742b7c1aecdd41c9f131cf0f99777cd3da57139bb2549`  
		Last Modified: Tue, 22 Dec 2026 00:49:05 GMT  
		Size: 20.4 KB (20427 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:stable-slim-trixie` - linux; ppc64le

```console
$ docker pull perl@sha256:cc3524d032cedc6909b2b47013079dbe9849a6cfdd16758410e717e452c1fbbf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.6 MB (66636569 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:640890c27ce6cfe31d300ac570d6cd925354ab6e21aec5c12e8a6decccabf267`
-	Default Command: `["perl5.44.0","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 05:00:55 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 01:11:21 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/L/LE/LEONT/perl-5.44.0.tar.gz -o perl-5.44.0.tar.gz     && echo '3b855066b92491cb40e86affb1ca57d1a388aa43e51b91c7806a32c2f65f96c3 *perl-5.44.0.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.44.0.tar.gz -C /usr/src/perl     && rm perl-5.44.0.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local  -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 01:11:22 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 01:11:22 GMT
CMD ["perl5.44.0" "-de0"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8cf64ac183441d36793746e5a54b0bd55d192caa687e8e548d935b5ea25c4e5`  
		Last Modified: Sat, 19 Dec 2026 05:11:06 GMT  
		Size: 135.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b74bf376b05721ecdf2bc806ada28650e13c9e8633326e3a34d8e17574bd9604`  
		Last Modified: Tue, 22 Dec 2026 01:11:52 GMT  
		Size: 32.9 MB (32897963 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37746ee7ea3fbbe5f860619a43457ddc835067b0013617aaf17bbcacc4eb2d15`  
		Last Modified: Tue, 22 Dec 2026 01:11:51 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:stable-slim-trixie` - unknown; unknown

```console
$ docker pull perl@sha256:8d7ade102b88e9a0f7ae14d68a200f7457289ecbf2cb899ca0b365eb4a451603
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4050062 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d9d6dddf878498e8d5b2325b227f925c0cb637eec600a8048d970c0fece3a99`

```dockerfile
```

-	Layers:
	-	`sha256:8417f5a0a850fb99e74d0bc510e1d22468ffa2f137007b317247430bc0ed811a`  
		Last Modified: Tue, 22 Dec 2026 01:11:52 GMT  
		Size: 4.0 MB (4029731 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8767c16d4b6082a9c84f72b0d49e514ee2265e49f7d04f860c225d2ddbb422db`  
		Last Modified: Tue, 22 Dec 2026 01:11:51 GMT  
		Size: 20.3 KB (20331 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:stable-slim-trixie` - linux; riscv64

```console
$ docker pull perl@sha256:7b08b9d939612cf013997966285230468948349cf6d1f2f742847a483fca8e05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **68.4 MB (68364171 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb01803a1b09ea1e5877cf3116c3f7440600bdcf2d60488ff0d7a34e46da7d39`
-	Default Command: `["perl5.44.0","-de0"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Fri, 27 Nov 2026 03:14:01 GMT
WORKDIR /usr/src/perl
# Fri, 27 Nov 2026 04:27:31 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/L/LE/LEONT/perl-5.44.0.tar.gz -o perl-5.44.0.tar.gz     && echo '3b855066b92491cb40e86affb1ca57d1a388aa43e51b91c7806a32c2f65f96c3 *perl-5.44.0.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.44.0.tar.gz -C /usr/src/perl     && rm perl-5.44.0.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local  -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-1.96.tar.gz'     && echo 'ab213691685fb2a576c669cbc8d9266f8165a31563ad15b7c4030b94adfc0753 *Net-SSLeay-1.96.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-1.96.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-1.96* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Fri, 27 Nov 2026 04:27:31 GMT
WORKDIR /usr/src/app
# Fri, 27 Nov 2026 04:27:31 GMT
CMD ["perl5.44.0" "-de0"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac58b6219669aad04ecaf678a50fd734be310fd8f011bb3d699ec25d4eb2f012`  
		Last Modified: Fri, 27 Nov 2026 04:29:56 GMT  
		Size: 134.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a8ac91de9ff813f76e48bce5ab720c98766c7542a1e7f567212c6009307ae6`  
		Last Modified: Fri, 27 Nov 2026 04:30:03 GMT  
		Size: 40.0 MB (40030257 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:249a062ee5df12defd008976944ec45824f457a90577a930a81a1b0b4247e43e`  
		Last Modified: Fri, 27 Nov 2026 04:29:56 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:stable-slim-trixie` - unknown; unknown

```console
$ docker pull perl@sha256:273b3d98d77ceec2662e06100100d83e439985fe988140a4b4cf1a801d03e028
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4024040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:25085f7238f5baaee21b7ab5f7554b6ed2b76ecd11d757f6a010498595acdf88`

```dockerfile
```

-	Layers:
	-	`sha256:17c9b57e9ccc060114df2998126de6d492d9ee495a495843ce852efbd019a4a7`  
		Last Modified: Fri, 27 Nov 2026 04:29:57 GMT  
		Size: 4.0 MB (4003709 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:28f30544b08fd2e9374b26bfdc74f6317ac143f0a16825b34432e8651891e625`  
		Last Modified: Fri, 27 Nov 2026 04:29:56 GMT  
		Size: 20.3 KB (20331 bytes)  
		MIME: application/vnd.in-toto+json

### `perl:stable-slim-trixie` - linux; s390x

```console
$ docker pull perl@sha256:0e47b2284bd389f90c83b7d44101c9a5837823b3118d4125b7cd0269102b2d79
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.5 MB (61526848 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d214024251237a02cc896280302f6434455807a9ad9eed1622b758f7720bab4`
-	Default Command: `["perl5.44.0","-de0"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:26:40 GMT
WORKDIR /usr/src/perl
# Tue, 22 Dec 2026 01:00:43 GMT
RUN apt-get update     && apt-get install -y --no-install-recommends        bzip2        ca-certificates        curl        dpkg-dev        gcc        libc6-dev        make        netbase        patch        zlib1g-dev        xz-utils        libssl-dev     && curl -fL https://cpan.metacpan.org/authors/id/L/LE/LEONT/perl-5.44.0.tar.gz -o perl-5.44.0.tar.gz     && echo '3b855066b92491cb40e86affb1ca57d1a388aa43e51b91c7806a32c2f65f96c3 *perl-5.44.0.tar.gz' | sha256sum --strict --check -     && tar --strip-components=1 -xaf perl-5.44.0.tar.gz -C /usr/src/perl     && rm perl-5.44.0.tar.gz     && cat *.patch | patch -p1     && gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"     && archBits="$(dpkg-architecture --query DEB_BUILD_ARCH_BITS)"     && archFlag="$([ "$archBits" = '64' ] && echo '-Duse64bitall' || echo '-Duse64bitint')"     && ./Configure -Darchname="$gnuArch" "$archFlag" -Duseshrplib -Dvendorprefix=/usr/local  -des     && make -j$(nproc)     && TEST_JOBS=$(nproc) make test_harness     && make install     && cd /usr/src     && curl -fLO https://www.cpan.org/authors/id/M/MI/MIYAGAWA/App-cpanminus-1.7049.tar.gz     && echo 'b9ffb88e62a06aa91bd7d5a28ef6bdbb942608aea90e3969aa29b33640035214 *App-cpanminus-1.7049.tar.gz' | sha256sum --strict --check -     && tar -xzf App-cpanminus-1.7049.tar.gz && cd App-cpanminus-1.7049     && perl -pi -E 's{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g' bin/cpanm     && perl -pi -E 's{try_lwp=>1}{try_lwp=>0}g' bin/cpanm     && perl bin/cpanm . && cd /root     && curl -fLO 'https://www.cpan.org/authors/id/C/CH/CHRISN/Net-SSLeay-2.00.tar.gz'     && echo '627696f75665d85f6ad0a1b46bbe1e2aec0d4e6a194d9b7168c81f477df8923f *Net-SSLeay-2.00.tar.gz' | sha256sum --strict --check -     && cpanm --notest --from $PWD Net-SSLeay-2.00.tar.gz     && curl -fLO 'https://www.cpan.org/authors/id/S/SU/SULLR/IO-Socket-SSL-2.099.tar.gz'     && echo 'a0be800ff4852b1567ee5500e772417ad7a360abff80c01b5b875c15d44be832 *IO-Socket-SSL-2.099.tar.gz' | sha256sum --strict --check -     && SSL_CERT_DIR=/etc/ssl/certs cpanm --from $PWD IO-Socket-SSL-2.099.tar.gz     && curl -fL https://raw.githubusercontent.com/skaji/cpm/v1.1.7/cpm -o /usr/local/bin/cpm     && echo '7375479d039ed1fc97e79e6a333b72e5536247d6fd52ca7e2aac16b0142da959 */usr/local/bin/cpm' | sha256sum --strict --check -     && chmod +x /usr/local/bin/cpm     && savedPackages="ca-certificates curl make netbase zlib1g-dev libssl-dev"     && apt-mark auto '.*' > /dev/null     && apt-mark manual $savedPackages     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && rm -fr /var/cache/apt/* /var/lib/apt/lists/*     && rm -fr /root/.cpanm /root/Net-SSLeay-2.00* /root/IO-Socket-SSL-2.099* /usr/src/perl /usr/src/App-cpanminus-1.7049* /tmp/*     && cpanm --version && cpm --version # buildkit
# Tue, 22 Dec 2026 01:00:43 GMT
WORKDIR /usr/src/app
# Tue, 22 Dec 2026 01:00:43 GMT
CMD ["perl5.44.0" "-de0"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd079857dedd1fbf5285531a927d6d41e3b1e8ffa7d0b9b568d8e1689335716b`  
		Last Modified: Sat, 19 Dec 2026 03:35:55 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9919812dbdd7e0f3e5819fe574985621978f19ac1d96ea9cd37818c2882da4ec`  
		Last Modified: Tue, 22 Dec 2026 01:01:25 GMT  
		Size: 31.5 MB (31532349 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e87df7900873da1f281bc9bc4d9f79ae727882853ee1c32530a972f5cb640aa`  
		Last Modified: Tue, 22 Dec 2026 01:01:00 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `perl:stable-slim-trixie` - unknown; unknown

```console
$ docker pull perl@sha256:30af356e2cd795c7e9f8e67829c1802e813c8b672a6b998de2b8ac8a3724d1d1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4046042 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:867a9703e9a6cf10e35eea942ceb56117762c5ed6eb62cc6bc698af2d9583aa5`

```dockerfile
```

-	Layers:
	-	`sha256:3b263f0a03d05714ae2796f91a17f1718f18914bcf8465e75ef142d03eaca4a9`  
		Last Modified: Tue, 22 Dec 2026 01:01:24 GMT  
		Size: 4.0 MB (4025791 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aebe5bb268d70e1a91eed667f6bb7fad6e0309fcc6c91add7c08a0802d52a5e0`  
		Last Modified: Tue, 22 Dec 2026 01:01:24 GMT  
		Size: 20.3 KB (20251 bytes)  
		MIME: application/vnd.in-toto+json
