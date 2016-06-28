## Shell
* [[find]]
* [[Solaris 기본 crontab LINK|http://levin01.tistory.com/1681]]

## Edit
* [[VI command Link|http://www.antsys.co.kr/data/vi_editor.htm]]

## solaris 10 sprac
* SVN Install
```
gzunzip apr-1.5.1-sol10-sun4v-CISS.gz
gzunzip apr-util-1.5.4-sol10-sun4v-CISS.gz
gzunzip pcre-8.37-sol10-sun4v-CISS.gz
gzunzip subversion-1.8.13-sol10-sun4v-CISS.gz

pkgadd -d apr-1.5.1-sol10-sun4v-CISS
pkgadd -d apr-util-1.5.4-sol10-sun4v-CISS
pkgadd -d pcre-8.37-sol10-sun4v-CISS
pkgadd -d subversion-1.8.13-sol10-sun4v-CISS

pkginfo
application CISSapr                          apr
application CISSapr-util                     apr-util
application CISSpcre                         pcre
application CISSsubversion                   subversion

pkgrm CISSsubversion
pkgrm CISSpcre
pkgrm CISSapr-util
pkgrm CISSapr
```

* [[Subversion - 오픈 소스 버전 제어 시스템 LINK|http://egloos.zum.com/tactlee/v/1594871]]
* [[솔라리스 11 에 SVN Server 설치, 설정 - OpenCSW LINK|http://1004lucifer.blogspot.kr/2015/07/solaris-solaris-11-svn-server.html]]
* [[SVN 명령어 및 기본 디렉토리 생성 , 설정 LINK|http://algina.tistory.com/162]]
* [[svn 저장소(repository) 추가하기 LINK|http://simryang.tistory.com/53]]
* [[솔라리스 openssl 설정 LINK|http://www.solanara.net/solanara/openssl]]
* [[솔라리스 ssh 설정 LINK|http://ksyjkh24.tistory.com/10]]
```
#svcs ssh
STATE        STIME       FMRI
online          12:00:00     svc:/network/ssh:default
#

1. 직접 재시작
#svcadm disable ssh [엔터] (ssh 서비스 비활성화)
#svcadm enable ssh [엔터] (ssh 서비스 활성화)

2. 재시작
#svcadm restart ssh
```
* [[SSH Key - 비밀번호 없이 로그인 LINK|https://opentutorials.org/module/432/3742]]

```
connect through Windows Putty but displays:
Couldn't agree a key exchange algorithm (available: gss-group1-sha1-toWM5S1w5Ew8Mqkay+al2g==)

Why? How can I solve it?
```
`Multiple causes can generate this error. Some possibilities:`
```
a) the ciphers between your client and server don't match; validate the Ciphers line /etc/ssh/sshd_config:
grep Ciphers /etc/ssh/sshd_config

b) your sshd is running without host keys (p.e. manually adding sshd to your system after install); generate the host keys:

/lib/svc/method/sshd -c
svcadm restart ssh
```