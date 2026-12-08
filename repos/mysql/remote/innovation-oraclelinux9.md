## `mysql:innovation-oraclelinux9`

```console
$ docker pull mysql@sha256:93c94e990e630c23f5ad4858b2c0484db7679c931b5cde924783c0cdc312223e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:innovation-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:b5f2c1dd03f6fc3ff1d2dbcdcb2419e379453aec8e13cc36217244c4048b1a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.0 MB (291950340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44616d33da17c02e696125137d25fd4207b591394e668eb2437bada903ed7689`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:30 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:32 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:32 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:17 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:17 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:07 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:05 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:05 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:05 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1142e2b9050eb141d0c12d71d1ea03b565e833c0f62796cbff58fa50148046a`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd97a6431128ad56743fbbbf28956676f55f12ecbb5b787739f85a59319f64c3`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 783.6 KB (783561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:432270b30eb0c75a18bb0468d22c16c6bfb4cb354830a612e06f26878a97403f`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 6.2 MB (6183814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a22a0d4f89fe69333f7e8b7a421161603716457f2b5b2b163074145a098c97`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43a61c73e5a2a7a977dafc46b09852de788f291ddb10857348d32a51b14a926b`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3124cde4f98a22e128bb0a4a42391078a2227b328ab304b8b0f2708b7e5ac27d`  
		Last Modified: Mon, 07 Dec 2026 23:11:35 GMT  
		Size: 63.8 MB (63778897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d84abe39df284f9b6d1d7164fcb4addc9bcdd845a5b2aae55c7bb525a0954d`  
		Last Modified: Mon, 07 Dec 2026 23:11:33 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc5547d34007c5d45b1e46b778f95c91190e387553ab983f6002d1dc13ecf2f`  
		Last Modified: Mon, 07 Dec 2026 23:11:37 GMT  
		Size: 181.2 MB (181242760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d357a4571b5437611d90745f5b02afa232295c92424aa1342c9600a628a42ba`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 5.2 KB (5230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:67f031f463785030642e01cfd69637e56c73a86b85f6f4a37111aa09c1cabcee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5357018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22fb3d13c445a68528fd91dd3da109bb65d2e5a3813173c6895932e98f9ed9cc`

```dockerfile
```

-	Layers:
	-	`sha256:d6a627507acf121ecca207a69e490159a15ac7b4cc53f86deea5ee883a9a5e6d`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 5.3 MB (5320739 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:467cb0c4fb609049ad654a7162cc92516d2319d7f30aec78e46b4279975981e8`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 36.3 KB (36279 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:innovation-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:79427fd08319d64e2b8472638f9a041a63f26dc9048aa231fb737973ad6e8044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.4 MB (288350037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf85acca84ffc6172dc1460a9aedf82d435b76776b53ed9690b51572c55e5454`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:23 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:25 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:25 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:10 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_MAJOR=innovation
# Mon, 07 Dec 2026 23:09:11 GMT
ENV MYSQL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:09:11 GMT
RUN set -eu; 	{ 		echo '[mysqlinnovation-server-minimal]'; 		echo 'name=MySQL innovation Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-innovation-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-innovation-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:03 GMT
ENV MYSQL_SHELL_VERSION=26.10.0.1-1.el9
# Mon, 07 Dec 2026 23:11:02 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:02 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:02 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733883b86e28514f167f8dfbfe3b126fb7bea82284604bf558a3b21b394656cc`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a11c07f1eec27ae0fad01214079c5ff77e76cfcd6ee8935c5dd53ec98b103657`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc5a637b5894310313afa3afed81b8a0e6a38e0bb5b97e763f02d267e1599f1`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.8 MB (5801196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c2d1d806231118005abf9c917bdbd7226b51a438eae15e1b98be2d323aa953`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 2.6 KB (2608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:797fe4961bbc80e0804769163ea6407710b180c9014f60e82074126adb5665c2`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 340.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5432dab6869aaba873dd90d561c8c4f49c4b8dbfa93c0c9fd7c5b7f5c34162b6`  
		Last Modified: Mon, 07 Dec 2026 23:11:32 GMT  
		Size: 63.8 MB (63804479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707fe45112c41c2ce1b32210ee69c0a9e1b85a2ecb33874e91ac85020a73e719`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 325.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a5651dcdc4e0c2a4c54fecb34aaeb5801c9da1d32b694509450bf913b243241`  
		Last Modified: Mon, 07 Dec 2026 23:11:34 GMT  
		Size: 179.5 MB (179509925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670fa7c1cbd458140e1b5a91257dbcaa546516a298f374542872af8423106525`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:innovation-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:ad1e0a25af6e8d33b331bfa79267950c23b6b594eb1946813610b4aed51fbb2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5355904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04842ec127b8d3716f5166906b0b7e30d98f830ac865ddc55eb8fa7f7a011c9`

```dockerfile
```

-	Layers:
	-	`sha256:363c5271eaa819427394168f33927458c94adefd045eb51ddc9c4cf34a6a9b1a`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 5.3 MB (5319248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ab8ae332d5a46083981c73712729478460c6d3560e8ff3647aa6848d15409be`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 36.7 KB (36656 bytes)  
		MIME: application/vnd.in-toto+json
