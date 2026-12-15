## `mysql:lts-oraclelinux9`

```console
$ docker pull mysql@sha256:2649e23cc0ddb47550b1d4159662390e43a2326a190ae40365479ef94bded9c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:lts-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:835e0f9229bca4b11f1b64ed1a199c94f6b9f2612d4658db6fc184ec9ac381ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (263003785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf5b408776199c8ec364844a07904d8dab63260562e0054bb47f3bb33a18b50f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:56 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:58 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:58 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:40 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:41 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:29 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:26 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:26 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:26 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82d0c50eb079db24d9becacfc5fd5ab3cf401e23c090fb1e7afe8b406ea59103`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148cdcae3966684c9c5a6405dd8aaceca35db4320d2904bbb5c618a183b29923`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:287490aab8a1ae6e6243cbbc7390b0670d0c64b6d4f6104883ca11efba9ced8c`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 6.2 MB (6185275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e7ddcc44b8c4816a4177491a5591b93825d8c56c35480651f6663016dd963ea`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c00065199cc745aff88c06a7eba56896e1b347eb89229689bb67337915da51a`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4874b56e73a18820cdd8f6f680579a54537b698099f5d107ca15e18178e5d6f6`  
		Last Modified: Mon, 14 Dec 2026 22:13:04 GMT  
		Size: 57.2 MB (57156014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a0b0fd5edb110f1214a34046278414599026cf72ce96915e164f86f224e4aa5`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a58cf0326b37c253ef6386077009e66cf7e1f89e3b6ee13d5186091e19aad8`  
		Last Modified: Mon, 14 Dec 2026 22:13:08 GMT  
		Size: 158.9 MB (158911290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aec7726bb42e565d4a6bd071ff572470243a89f471f443698a4b9a5554d66f7a`  
		Last Modified: Mon, 14 Dec 2026 22:13:02 GMT  
		Size: 5.2 KB (5229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:0545a67ac3d0a7020a06b85dd11f5bb34c6e9749cc941118b4c78be69bc7b4d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68143fcb06531d9eb3bd35197164e4ff90cb94a176a1b0309d30579f21a91dfe`

```dockerfile
```

-	Layers:
	-	`sha256:b7d2b7fb4b887b1c841a4d3865162ce07a6b973113353ac7f308223833c33ac6`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 16.8 MB (16782449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57c8430993ae54669ce4b6f48b94e9d863c04780a30641d20320025319888ee8`  
		Last Modified: Mon, 14 Dec 2026 22:13:00 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:lts-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:660b1c062df7e2bf2b15d531d0c0cdf1a9cfaa0a3621cb54ca16de68ada8002a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259400495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7dbca38bac14ea5ecd33854c1403788c0e1fd2e7e20b8f6fc7ac2eca86e8832e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:45 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 14 Dec 2026 22:09:47 GMT
ENV GOSU_VERSION=1.19
# Mon, 14 Dec 2026 22:09:47 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 22:10:30 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 14 Dec 2026 22:10:31 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 14 Dec 2026 22:10:31 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 14 Dec 2026 22:11:20 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 14 Dec 2026 22:12:20 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 22:12:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:12:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:12:20 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 14 Dec 2026 22:12:20 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1484b6b6953d4ca35909083e19892aadd2a246119225eb51b6d8fda9bc30f24a`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bab5113d40aef160d76eae613cc5a7df61ebe432cb3e4cc7faea894f031e6cf`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 737.5 KB (737526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9626714bb788c568e2f9711a513acaf272b8633b78fad7d7cd210c2696071d19`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 5.8 MB (5800620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3019c203094f03cf9bc8a256840959ac2c93a1d2f079a8f32443718909cce536`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 2.6 KB (2609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3151fa7dd35b507504b31bf84beacd283f54a6e47b3bf75ae5c46f29ccba7a97`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1efe561aba1508041010d4bccc4f6cfade8cd7aec9c117612783d9e21725cfeb`  
		Last Modified: Mon, 14 Dec 2026 22:12:59 GMT  
		Size: 57.2 MB (57168795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd47f0cf9a5e3ffed25f6f2970b5f4c4ff462f16238b5c79b1fb654d95fdce8c`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0991a53ffecdd5b6a115331113256046a3074c73d8f1196b8b53a2a74d301795`  
		Last Modified: Mon, 14 Dec 2026 22:13:01 GMT  
		Size: 157.2 MB (157190548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd92bcfcddf872c02fb256b46a1713cb162d7b322f65185fa1a5a474dcc9d92e`  
		Last Modified: Mon, 14 Dec 2026 22:12:58 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:400e6eff05ee1eb391d6bc6c7d6d881fdf2a5e74ec3d449ec4a0b1f971c3a2d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6deb623e7b4767d577d7756ae32333d43b996d773b13a541b0bbe0410ac163b6`

```dockerfile
```

-	Layers:
	-	`sha256:be0acc8c2cedb3a340450e77fc5f6ccbe039871a3e5958b59c21d1e42a725ce8`  
		Last Modified: Mon, 14 Dec 2026 22:12:56 GMT  
		Size: 16.8 MB (16780921 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5206697951a146033849d8fb59de1379216855aa2a6341c6359d09993d81b43`  
		Last Modified: Mon, 14 Dec 2026 22:12:55 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json
