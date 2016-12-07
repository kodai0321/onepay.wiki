Welcome to the onepay wiki!

install tutrial aws ec2 amazon linux

lamp enviromnt complete!

//phalcon install
1. sudo yum install php56-devel pcre-devel gcc make git 
2. git clone git://github.com/phalcon/cphalcon.git 
3.cd cphalcon/build 
4.sudo ./install 
5.sudo vim /etc/php.d/phalcon.ini 
````extension=phalcon.so ````

//apache restart
1. sudo apachectl restart

//phalcon devtool install
1. git clone git://github.com/phalcon/phalcon-devtools.git
2. sudo mv phalcon-devtools /usr/local/src
3. cd /usr/local/src/phalcon-devtools
4. . ./phalcon.sh 
5. export PTOOLSPATH=/usr/local/src/phalcon-devtools/
6. export PATH=$PATH:/usr/local/src/phalcon-devtools

//create pro 
1. cd /var/www/
2. phalcon project onepay simple

//cache permission change
1. chmod -R 777 onepay/cache



very rough introduction! please contact me!

mail : kodai.masuda@gmail.com