Welcome to the onepay wiki!<br>

install tutrial aws ec2 amazon linux<br>

lamp enviromnt complete!<br>

//phalcon install<br>
1. sudo yum install php56-devel pcre-devel gcc make git <br>
2. git clone git://github.com/phalcon/cphalcon.git <br>
3.cd cphalcon/build <br>
4.sudo ./install <br>
5.sudo vim /etc/php.d/phalcon.ini <br>
````extension=phalcon.so ````<br>

//apache restart<br>
1. sudo apachectl restart<br>

//phalcon devtool install<br>
1. git clone git://github.com/phalcon/phalcon-devtools.git<br>
2. sudo mv phalcon-devtools /usr/local/src<br>
3. cd /usr/local/src/phalcon-devtools<br>
4. . ./phalcon.sh <br>
5. export PTOOLSPATH=/usr/local/src/phalcon-devtools/<br>
6. export PATH=$PATH:/usr/local/src/phalcon-devtools<br>

//create pro <br>
1. cd /var/www/<br>
2. phalcon project onepay simple<br>

//cache permission change<br>
1. chmod -R 777 onepay/cache<br>



very rough introduction! please contact me!<br>

mail : kodai.masuda@gmail.com<br>