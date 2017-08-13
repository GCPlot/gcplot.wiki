```    1  htop
    2  apt-get update
    3  apt-get install htop
    4  htop
    5  df -h
    6  ifconfig
    7  ping 78.46.71.69
    8  ping 88.198.21.103
    9  apt-get install python
   10  apt-get update
   11  apt-get install python
   12  cd /etc/apt
   13  ls
   14  nano sources.list
   15  vim sources.list
   16  apt-get update
   17  apt-get install nano
   18  htop
   19  ps -u root
   20  ps -u root | grep appstreamcli
   21  less /etc/gai.conf
   22  apt-get install nano
   23  vim /etc/gai.conf
   24  less /etc/gai.conf
   25  apt-get install nano
   26  apt-get install python
   27  cd /usr/lib/jvm
   28  ls
   29  rm -rf *
   30  cd /usr/lib/jvm
   31  ls
   32  java -version
   33  cd /usr/lib/jvm
   34  ls
   35  java -version
   36  less /etc/environment
   37  echo JAVA_HOME
   38  echo $JAVA_HOME
   39  java -version
   40  nano /etc/environment
   41  java -version
   42  htop
   43  ls
   44  apt-get install cassandra
   45  less /etc/apt/sources.list.d/cassandra.sources.list
   46  tee
   47  cd /etc/apt/sources.list.d/
   48  ls
   49  less /etc/apt/sources.list.d/cassandra.sources.list
   50  deb http://www.apache.org/dist/cassandra/debian 39x main' | tee -a /etc/apt/sources.list.d/cassandra.sources.list
   51  echo 'deb http://www.apache.org/dist/cassandra/debian 39x main' | tee -a /etc/apt/sources.list.d/cassandra.sources.list
   52  less /etc/apt/sources.list.d/cassandra.sources.list
   53  rm -rf /etc/apt/sources.list.d/cassandra.sources.list
   54  cd /etc/apt/sources.list.d
   55  ls
   56  less cassandra.sources.list 
   57  apt-get install cassandra
   58  service cassandra status
   59  htop
   60  apt-get install cassandra
   61  apt-key list
   62  apt-key update
   63  gpg --keyserver pgp.mit.edu --recv-keys 2B5C1B00
   64  gpg --export --armor 2B5C1B00 | sudo apt-key add -
   65  gpg --keyserver pgp.mit.edu --recv-keys F758CE318D77295D
   66  gpg --export --armor F758CE318D77295D | sudo apt-key add -
   67  gpg --keyserver pgp.mit.edu --recv-keys 0353B12C
   68  gpg --export --armor 0353B12C | sudo apt-key add -
   69  sudo apt-get update
   70  gpg --export --armor A278B781FE4B2BDA | sudo apt-key add -
   71  curl https://www.apache.org/dist/cassandra/KEYS | sudo apt-key add -
   72  sudo apt-get update
   73  service cassandra status
   74  htop
   75  cqlsh
   76  ifconfig
   77  htop
   78  cd /var/log/cassandra
   79  ls
   80  ls -la
   81  less debug.log
   82  ls
   83  cd /var/lib/cassandra
   84  ls
   85  cd data
   86  ls
   87  cd system
   88  ls
   89  cd -
   90  ls
   91  cp -rf * ~/_data
   92  mkdir ~/_data
   93  cp -rf * ~/_data
   94  rm -rf *
   95  ls
   96  cd -
   97  cd ..
   98  ls
   99  cd data
  100  ls
  101  cd .
  102  cd ..
  103  ls
  104  cd commitlog/
  105  ls
  106  rm -rf *
  107  ls
  108  cd -
  109  ls
  110  cd hints
  111  ls
  112  cd -
  113  cd saved_caches/
  114  ls
  115  rm -rf *
  116  ls
  117  cd -
  118  ls
  119  htop
  120  cd /var/log
  121  ls
  122  cd cassandra/
  123  ls
  124  ls 
  125  less gc.log.0.current 
  126  cqlsh
  127  cqlsh -u cassandra -p cassandra
  128  cqlsh csd.gcplot.cokm -u cassandra -p cassandra
  129  cqlsh csd.gcplot.com -u cassandra -p cassandra
  130  cqlsh csd.gcplot.com -u cassandra -p DI82WGBGLF8eUw5lWt
  131  cd ~
  132  ls
  133  touch scheme.cql
  134  nano scheme.cql
  135  cqlsh csd.gcplot.com -u cassandra -p DI82WGBGLF8eUw5lWt -f scheme.cql
  136  cqlsh csd.gcplot.com -u cassandra -p DI82WGBGLF8eUw5lWt
  137  htop
  138  cd /var/lib/cassandra
  139  ls
  140  cd data
  141  ls
  142  cd gcplot
  143  ls
  144  ls -la
  145  cd gc_event-01d186e0c1bc11e6a114df861585bea6
  146  ls
  147  cd backups
  148  ls
  149  cd -
  150  cd ~
  151  htop
  152  cd 
  153  ls
  154  pw
  155  pwd
  156  wget https://orientdb.com/download.php?file=orientdb-community-2.2.13.tar.gz
  157  ls
  158  ls -la
  159  wget https://orientdb.com/download.php
  160  curl https://orientdb.com/download.php
  161  cd /opt
  162  ls
  163  cd orientdb
  164  ls
  165  cd config
  166  ls
  167  less orientdb-server-log.properties
  168  ls
  169  less orientdb-server-log.properties
  170  cat orientdb-server-log.properties
  171  ls
  172  less automatic-backup.json 
  173  cd -
  174  ls
  175  cd databases/
  176  ls
  177  cd -
  178  ls
  179  cd bin
  180  ls
  181  cd -
  182  ls
  183  cd ~
  184  ls
  185  if chkconfig --list | grep -q orientdb; then echo true; else echo false; fi;
  186  cd /etc/init.d
  187  ls
  188  less orientdb 
  189  ls -la
  190  cd /opt
  191  ls
  192  htop
  193  cd /var/log/orientdb/
  194  ls
  195  ls -la
  196  less orientdb.err
  197  less orientdb.log
  198  ps -u orientdb
  199  ps -u cassandra
  200  htop
  201  cd /var/lib/orientdb/
  202  ls
  203  cd gcplot
  204  ls
  205  cd -
  206  ls
  207  ps
  208  htop
  209  top
  210  htop
  211  cd /var/log/orientdb
  212  ls
  213  ls -la
  214  less gc.log.0.current
  215  htop
  216  curl csd.gcplot.com:9042
  217  htop
  218  ps -u orientdb
  219  service orientdb stop
  220  htop
  221  service orientdb xstop
  222  service orientdb status
  223  htop
  224  ps -u orientdb
  225  htop
  226  ps -u orientdb
  227  service orientdb start
  228  service orientdb stop
  229  ps -u orientdb
  230  service orientdb status
  231  kill 27017
  232  htop
  233  service orientdb start
  234  htop
  235  PID=` ps auxw | grep 'orientdb.www.path' | grep java | grep -v grep | awk '{print $2}'`
  236  echo $PID
  237  ps -u orientb
  238  ps -u orientdb
  239  cd /opt/orientdb
  240  ls
  241  cd bin
  242  ls
  243  less orientdb.sh 
  244  ./orientdb.sh status
  245  which orientdb
  246  cd /etc/init.d
  247  ls
  248  ./orientdb status
  249  ./orientdb stop
  250  htop
  251  ./orientdb stop
  252  ./orientdb status
  253  ./orientdb stop
  254  htop
  255  sudo su orientdb
  256  ls
  257  service orientdb status
  258  service cassandra status
  259  ls
  260  ps -u gcserver
  261  ps -u orientdb
  262  kill 30961
  263  ./orientdb status
  264  ./orientdb start
  265  hto
  266  ./orientdb stop
  267  ./orientdb status
  268  htop
  269  ps -u orientdb
  270  kill 31511
  271  cd /opt
  272  cd orientdb/
  273  ls
  274  cd bin
  275  ls
  276  less shutdown.sh
  277  cd -
  278  ls
  279  cd log
  280  ls
  281  less orientdb.err
  282  rm -rf *
  283  ps -u orientdb
  284  service orientdb start
  285  ls
  286  htop
  287  ls
  288  htop
  289  service orientdb start
  290  htop
  291  ps -u orientdb
  292  ls
  293  ps -u orientdb
  294  cd /etc/init.d
  295  ./orientdb stop
  296  ps -u orientdb
  297  cd /opt/
  298  ls
  299  cd orientdb/
  300  ls
  301  cd bin
  302  ls
  303  ./shutdown.sh 
  304  ды
  305  ls
  306  less shutdown.sh
  307  cat shutdown.
  308  cat shutdown.sh
  309  ./shutdown.sh 
  310  ifconfig | grep eht0
  311  ifconfig 
  312  ifconfig | grep 'eth0'
  313  ifconfig | grep -A 2 'eth0'
  314  ifconfig | grep -A 1 'eth0'
  315  ifconfig | grep -A 1 'eth0' | grep 'inet addr:'
  316  ifconfig | grep -A 1 'eth0' | grep 'inet addr:' | cut ':'
  317  ifconfig | grep -A 1 'eth0' | grep 'inet addr:' | sed ':'
  318  ifconfig | grep -A 1 'eth0' | grep 'inet addr:' | cut -f 1
  319  ifconfig | grep -A 1 'eth0' | grep 'inet addr:' | cut -f 2
  320  ifconfig | grep -A 1 'eth0' | grep 'inet addr:' | sed s/:/\\n/g
  321  ifconfig | grep -A 1 'eth0' | grep 'inet addr:' | sed s/inet addr:/\\n/g | 
  322  ifconfig | grep -A 1 'eth0' | grep 'inet addr:' | sed s/addr:/\\n/g | 
  323  ifconfig | grep -A 1 'eth0' | grep 'inet addr:' | sed s/:/\\n/g | 
  324  ifconfig | grep -A 1 'eth0' | grep 'inet addr:' | sed s/:/\\n/g 
  325  ifconfig | grep -A 1 'eth0' | grep 'inet addr:' | sed s/inet addr:/\\n/g 
  326  ifconfig | grep -A 1 'eth0' | grep 'inet addr:' | sed /inet addr:/\\n/g 
  327  ifconfig | grep -A 1 'eth0' | grep 'inet addr:' | sed s/:/\\n/g 
  328  ifconfig | grep -A 1 'eth0' | grep 'inet addr:' | sed s/:/\\n/g | grep -v 'inet addr'
  329  ifconfig | grep -A 1 'eth0' | grep 'inet addr:' | sed s/:/\\n/g | grep -v 'inet addr' | head -1
  330  ifconfig | grep -A 1 'eth0' | grep 'inet addr:' | sed s/:/\\n/g | grep -v 'inet addr' | head -1 | cut -f 1
  331  ifconfig | grep -A 1 'eth0' | grep 'inet addr:' | sed s/:/\\n/g | grep -v 'inet addr' | head -1 | cut -F' ' -f 1
  332  ifconfig | grep -A 1 'eth0' | grep 'inet addr:' | sed s/:/\\n/g | grep -v 'inet addr' | head -1 | -d 
  333  ifconfig | grep -A 1 'eth0' | grep 'inet addr:' | sed s/:/\\n/g | grep -v 'inet addr' | head -1 | cut -d' ' -f 1
  334  ls
  335  cd -
  336  ls
  337  cd bin
  338  ls
  339  ./shutdown.sh 
  340  ps -u orientdb
  341  kill 32745
  342  ls
  343  ps -u orientdb
  344  service orientdb start
  345  systemctl daemon-reload
  346  service orientdb start
  347  ps -u orientdb
  348  htop
  349  ps -u orientdb
  350  service orientdb start
  351  lsps -u orientdb
  352  ps -u orientdb
  353  less orientdb.upstart
  354  ./server.sh 
  355  ls
  356  ./orientdb.sh start
  357  ps -u orientdb
  358  kill 15326
  359  kill 15333
  360  ps -u orientdb
  361  ls
  362  ./orientdb.sh start
  363  ps -u orientdb
  364  htop
  365  ps -u orientdb
  366  ./orientdb.sh stop
  367  ps -u orientdb
  368  ./orientdb.sh stop
  369  ./shutdown.sh
  370  ps -u gcserver
  371  ps -u orientdb
  372  kill 15418
  373  kill 15425
  374  ls
  375  nano shutdown.sh
  376  ./shutdown.sh
  377  ./orientdb.sh start
  378  ./shutdown.sh
  379  ps -u orientdb
  380  ls
  381  cd -
  382  ls
  383  cd bin
  384  ls
  385  ps -u orientdb
  386  kill 15664
  387  ps -u orientdb
  388  kill 15671
  389  ./orientdb.sh start
  390  ps -u orientdb
  391  ls
  392  ls -la
  393  ls
  394  ./shutdown.sh
  395  ps -u orientdb
  396  kill 16981
  397  kill 16988
  398  ls
  399  cd -
  400  cd bin
  401  ls
  402  ps -u orientdb
  403  kill 17559
  404  kill 17566
  405  ps -u orientdb
  406  htop
  407  ls
  408  cd -
  409  cd bin
  410  ls
  411  ./shutdown.sh
  412  ps -u orientdb
  413  service orientdb status
  414  service orientdb stop
  415  systemctl daemon-reloa
  416  service orientdb start
  417  ps -u orientdb
  418  service orientdb stop
  419  ps -u orientdb
  420  service orientdb start
  421  ps -u orientdb
  422  htop
  423  ps -u orientdb
  424  htop
  425  service cassandra start
  426  service orientdb start
  427  htop
  428  java -version
  429  htop
  430  service cassandra start
  431  htop
  432  service cassandra start
  433  htop
  434  cd /var/log/cassandra
  435  ls
  436  less system.log
  437  service cassandra start
  438  htop
  439  service cassandra stop
  440  service cassandra start
  441  htop
  442  service gcserver stop
  443  service orientdb stop
  444  service orientdb start
  445  htop
  446  ls
  447  cd /var/lib/cassandra
  448  ls
  449  cd ~
  450  ls
  451  htop
  452  cd /tmp
  453  ls
  454  cd java
  455  ls
  456  cd -
  457  ls
  458  df -h
  459  htop
  460  service cassandra stop
  461  service orientdb stop
  462  service orientdb star
  463  service cassandra start
  464  htop
  465  docker ps
  466  htop
  467  df -h
  468  nano /etc/sysctl.conf
  469  sysctl -p /etc/sysctl.conf
  470  echo '16777216' > /proc/sys/net/core/rmem_max
  471  echo '16777216' > /proc/sys/net/core/wmem_max
  472  cd /var/log/cassandra
  473  ls
  474  less gc.log.0.current 
  475  ls
  476  cd /var/log/orientdb
  477  ls
  478  less gc.log.0.current 
  479  nano /etc/sysctl.conf
  480  sysctl -p
  481  cd /opt/orientdb
  482  ls
  483  cd config
  484  ls
  485  less orientdb-server-config.xml
  486  cd /var/log/orientdb
  487  ls
  488  ls -lta
  489  less orientdb.err
  490  grep "Broken pipe" orient.err
  491  grep "Broken pipe" orientdb.err
  492  less orient-server.log.0
  493  service orientdb stop
  494  service orientdb start
  495  ps -u orientdb
  496  service orientdb stop
  497  ps -u orientdb
  498  service orientdb start
  499  htop
  500  htop
  501  cd /etc/cassandra
  502  ls
  503  less cassandra-env.sh
  504  cat cassandra-env.sh 
  505  ls -la
  506  htop
  507  cd /var/log/cassandra/
  508  ls
  509  less debug.log
  510  cd /usr/share/cassandra
  511  ls
  512  cd lib
  513  ls
  514  ls -la
  515  rm -rf metrics-graphite-2.2.0.jar
  516  ls
  517  cd /var/log/cassandra/
  518  ls
  519  less debug.log 
  520  htop
  521  docker ps
  522  df -h
  523  cd /var/log/cassandra
  524  ls
  525  less gc.log.0.current 
  526  ls -la
  527  service cassandra stop
  528  service cassandra start
  529  htop
  530  cd /var/log/cassandra
  531  ls
  532  less debug.log 
  533  hostname
  534  service collectd stop
  535  servie collectd stop
  536  service collectd stop
  537  cd /var/lib/collectd/rrd/
  538  ls
  539  cd csd.gcplot.com/
  540  ls
  541  rm -rf *
  542  cd -
  543  ls
  544  cd odb.gcplot.com/
  545  rm -rf *
  546  cd -
  547  ls
  548  cd Ubuntu-1604-xenial-64-minimal/
  549  ls
  550  rm -rf *
  551  ls
  552  cd -
  553  htop
  554  df -h
  555  htop
  556  ps
  557  ps -u root
  558  ps -u root | grep 'raid'
  559  less /etc/collectd/collectd.conf
  560  service collectd start
  561  htop
  562  less /var/log/collectd.log 
  563  service collectd restart
  564  less /var/log/collectd.log 
  565  service collectd restart
  566  less less /var/log/collectd.log 
  567  service collectd stop
  568  service collectd start
  569  df -h
  570  cpufreq-info 
  571  cpufreq-set -g performance
  572  cpufreq-info 
  573  cpufreq-set -g ondemand
  574  cpufreq-info 
  575  cpufreq-info -d 3.40Ghz -u 3.40Ghz
  576  cpufreq-info -d 3.40Ghz
  577  cpufreq-set -u 3.40Ghz -d 3.40Ghz
  578  cpufreq-info -d 3.40Ghz
  579  cpufreq-info
  580  cpufreq-set -g performance
  581  df -h
  582  htop
  583  cpufreq-set -g userspace
  584  cpufreq-info 
  585  cpufreq-info -f 3.47Ghz
  586  cpufreq-info 
  587  cpufreq-info -u 3.47Ghz
  588  cpufreq-set -u 3.47Ghz
  589  cpufreq-info 
  590  cpufreq-set -g userspace
  591  cpufreq-info 
  592  cpufreq-set -g userspace
  593  cpufreq-set -f 3.47Ghz
  594  cpufreq-info 
  595  cpufreq-set -g performance
  596  cpufreq-info 
  597  cpufreq-set -g userspace
  598  cpufreq-info 
  599  cpufreq-set -g performance
  600  cpufreq-set -c 0 -g performance
  601  cpufreq-set -c 0 -g userspace
  602  cpufreq-set -c 1 -g userspace
  603  cpufreq-set -c 2 -g userspace
  604  cpufreq-set -c 3 -g userspace
  605  cpufreq-set -c 4 -g userspace
  606  cpufreq-set -c 5 -g userspace
  607  cpufreq-set -c 6 -g userspace
  608  cpufreq-set -c 7 -g userspace
  609  cpufreq-set -c 8 -g userspace
  610  cpufreq-set -c 9 -g userspace
  611  cpufreq-set -c 10 -g userspace
  612  cpufreq-set -c 11 -g userspace
  613  cpufreq-info
  614  cpufreq-set -c 11 -f 3.47Ghz
  615  cpufreq-info
  616  cpufreq-set -c 10 -f 3.47Ghz
  617  cpufreq-set -c 9 -f 3.47Ghz
  618  cpufreq-set -c 8 -f 3.47Ghz
  619  cpufreq-set -c 7 -f 3.47Ghz
  620  cpufreq-set -c 6 -f 3.47Ghz
  621  cpufreq-set -c 5 -f 3.47Ghz
  622  cpufreq-set -c 4 -f 3.47Ghz
  623  cpufreq-set -c 3 -f 3.47Ghz
  624  cpufreq-set -c 2 -f 3.47Ghz
  625  cpufreq-set -c 1 -f 3.47Ghz
  626  cpufreq-set -c 0 -f 3.47Ghz
  627  cpufreq-info
  628  df -h
  629  top
  630  history | grep cql
  631  cqlsh csd.gcplot.com -u cassandra -p DI82WGBGLF8eUw5lWt
  632  cd /var/log/cassandra
  633  ls
  634  less gc.log.0.current 
  635  ls -la
  636  cd /var/log/cassandra
  637  ls
  638  ls -la
  639  less gc.log.0.current
  640  cd /var/log/cassandra
  641  ls
  642  ls -la
  643  less gc.log.0.current
  644  df -h
  645  htop
  646  ps -u cassandra
  647  ps -u orientdb
  648  cd /var/log/cassandra
  649  ls
  650  less gc.log.0.current
  651  ls -la
  652  pw
  653  pwd
  654  htop
  655  cd /var/log/cassandra
  656  ls
  657  less gc.log.0.current 
  658  ls -la
  659  pwd
  660  cqlsh csd.gcplot.com -u cassandra -p DI82WGBGLF8eUw5lWt
  661  cd /opt
  662  ls
  663  cd orientdb/
  664  ls
  665  cd config
  666  ls
  667  ls -la
  668  less orientdb-server-config.xml
  669  cd /var/
  670  ls
  671  cd /opt
  672  ls
  673  cd orientdb/
  674  ls
  675  cd config/
  676  ls
  677  ls -la
  678  less orientdb-server-config.xml
  679  cd /var/lib/orientdb
  680  ls
  681  cp -R /var/lib/orientdb /root/odb_24.01.17
  682  ls
  683  cd ~
  684  ls
  685  cd odb_24.01.17/
  686  ls
  687  df -h
  688  ls
  689  cd /var/log/cassandra
  690  ls
  691  pwd
  692  df -h
  693  cd /var
  694  ls
  695  which cassandra
  696  less /usr/sbin/cassandra
  697  cd lib
  698  ls
  699  cd cassandra/
  700  ls
  701  cd data
  702  ls
  703  cd -
  704  ls
  705  cd commitlog/
  706  ls
  707  ls -la
  708  less CommitLog-6-1482165769183.log
  709  ls -lta
  710  cd /home/gcserver/
  711  cd /var/log/cassandra
  712  ls
  713  ls -la
  714  less gc.log.0.current
  715  pwd
  716  cd /var/log/orientdb
  717  ls
  718  less gc.log.0.current  
  719  pwd
  720  date
  721  ls
  722  df -h
  723  cd /var/lib/cassandra/
  724  ls
  725  du
  726  df -h
  727  dmidecode --type 17  | grep -i speed
  728  apt-get install dmidecode
  729  dmidecode --type 17  | grep -i speed
  730  ls
  731  nano plot.yml
  732  ar xvzf jpigsty-0.0.1.tar.gz
  733  tar xvzf jpigsty-0.0.1.tar.gz
  734  ./jpigsty-0.0.1/bin/jpigsty -p plot.yml
  735  nano plot.yml
  736  ./jpigsty-0.0.1/bin/jpigsty -p plot.yml
  737  cqlsh csd.gcplot.com -u cassandra -p DI82WGBGLF8eUw5lWt
  738  cd /var/log/cassandra
  739  ls
  740  ls -la
  741  ls
  742  df -h
  743  cd /var/lib/orientdb
  744  ls
  745  cd ..
  746  cp orientdb ~/orientdb
  747  ls
  748  cd ~
  749  ls
  750  cd -
  751  cp -R orientdb ~/orientdb
  752  ls
  753  cd -
  754  ls
  755  ls -la
  756  cd orientdb/
  757  du
  758  cd -
  759  ls
  760  tar -czvf orientdb.tar.gz ~/orientdb
  761  ls
  762  ls -la
  763  cd /var/lib/cassandra/
  764  ls
  765  ls -la
  766  cd -
  767  cd .
  768  cd ..
  769  ls -la
  770  cp -R cassandra ~/cassandra
  771  cd ~
  772  ls -la
  773  cd cassandra
  774  ls
  775  du
  776  cd -
  777  tar -czvf cassandra.tar.gz ~/cassandra
  778  ls -la
  779  rm -rf cassandra.tar.gz
  780  rm -rf orientdb
  781  rm -rf orientdb.tar.gz 
  782  rm -rf cassandra
  783  df -h
  784  cqlsh csd.gcplot.com -u cassandra -p DI82WGBGLF8eUw5lWt
  785  cd /opt/orientdb
  786  ls
  787  less readme.txt 
  788  cd bin
  789  sl
  790  ls
  791  ./console.sh
  792  htop
  793  df -h
  794  less /proc/cpuinfo
  795  cpufreq
  796  less /proc/cpuinfo
  797  ping 176.9.31.44
  798  cd /var/lib/cassandra
  799  ls
  800  cd /etc/init.d/
  801  ls
  802  less cassandra 
  803  cd /etc/cassandra
  804  ls
  805  grep cassandra.yaml batch_size_fail_threshold_in_kb
  806  grep batch_size_fail_threshold_in_kb cassandra.yaml 
  807  htop
  808  iostats 5 5
  809  iostat 5 5
  810  d f-h
  811  df -h
  812  htop
  813  cd /var/log/cassandra
  814  ls -la
  815  htop
  816  cd /var/log/cassandra
  817  df -h
  818  ls
  819  ls -la
  820  pwd
  821  history | grep cqlsh
  822  csd.gcplot.com -u cassandra -p DI82WGBGLF8eUw5lWt
  823  cqlsh csd.gcplot.com -u cassandra -p DI82WGBGLF8eUw5lWt
  824  cd /etc/init.d
  825  less orientdb 
  826  su - root -c "echo test"
  827  a=$(su - root -c "echo test")
  828  echo $a
  829  cd /etc/init.d
  830  ls
  831  less orientdb 
  832  su root -c 'cat orientdb'
  833  apt-get update
  834  nano /etc/apt/sources.list.d/fury.list
  835  apt-get update
  836  apt-get install gcpc
  837  service gcpc status
  838  apt-get remove gcpc
  839  uname
  840  cd /boot
  841  ls
  842  ls -la
  843  df -h
  844  rm -rf /var/log/gcpc
  845  rm -rf /var/lib/gcpc
  846  rm -rf /etc/default/gcpc
  847  rm -rf /etc/init.d/gcpc
  848  ls
  849  hostname cassandra
  850  ls
  851  less /etc/apt/sources.list.d/fury.list
  852  rm -rf /etc/apt/sources.list.d/fury.list
  853  echo "deb [trusted=yes] https://repo.fury.io/gcplotdev/ /" >> /etc/apt/sources.list.d/fury.list
  854  less /etc/apt/sources.list.d/fury.list
  855  apt-get install gcpc
  856  df -h
  857  htop
  858  df -h
  859  ifconfig
  860  cd /var/lib/cassandra/data
  861  ls
  862  cd gcplot
  863  ls -la
  864  pwd
  865  cd ..
  866  ls
  867  cd gcplot
  868  ls
  869  ls -la
  870  tableslurp
  871  ls
  872  ls -la
  873  service cassandra stop
  874  service cassandra 
  875  service cassandra force-reload
  876  ps -u cassanra
  877  ps -u cassandra
  878  service cassandra start
  879  htop
  880  ps -u cassandra
  881  cd /var/lib/cassandra
  882  ls
  883  cd data
  884  ls
  885  cd gcplot
  886  ls
  887  ls -la
  888  cd gc_event-01d186e0c1bc11e6a114df861585bea6
  889  ls
  890  ls -la
  891  cd backups/
  892  ls -la
  893  cd ..
  894  ls -la
  895  cd ..
  896  cd /var/log/cassandra
  897  ls -la
  898  service cassandra start
  899  ps -u cassandra
  900  ls -la
  901  service cassandra status
  902  service cassandra stop
  903  service cassandra status
  904  nano /etc/init.d/cassandra
  905  echo $JAVA_HOME
  906  nano /etc/init.d/cassandra
  907  cd /etc/cassandra
  908  ls
  909  nano cassandra-env.sh 
  910  nano /etc/init.d/cassandra
  911  /etc/init.d/cassandra start
  912  systemctl daemon-reload
  913  /etc/init.d/cassandra stop
  914  /etc/init.d/cassandra start
  915  ps -u cassandra
  916  ls
  917  nano cassandra-env.sh 
  918  cd /var/log/cassandra
  919  ls -la
  920  service cassandra stop
  921  service cassandra start
  922  ps -u cassandra
  923  ps -u cassandra -f
  924  service cassandra stop
  925  service cassandra start
  926  ps -u cassandra -f
  927  cd /etc/cassandra
  928  ls -la
  929  grep com.sun.management.jmxremote.rmi.port cassandra-env.sh 
  930  sudo lsof -i
  931  sudo netstat -tulpn
  932  hostname csd.gcplot.com
  933  sudo netstat -tulpn
  934  service cassandra stop
  935  service cassandra start
  936  ps -u cassandra
  937  cd /var/log/cassandra
  938  ls -la
  939  less system.log
  940  htop
  941  less system.log
  942  history | grep cqlsh
  943  cqlsh csd.gcplot.com -u cassandra -p DI82WGBGLF8eUw5lWt
  944  less system.log
  945  nodetool status
  946  ls -la
  947  cd /etc/cassandra
  948  ls
  949  nano cassandra-env.sh 
  950  service cassandra restart
  951  ps -u cassandra
  952  cd /var/log/cassandra
  953  ls -la
  954  less system.log
  955  htop
  956  nodetool status
  957  sudo netstat -tulpn
  958  cd /etc/cassandra
  959  ls
  960  nano cassandra-env.sh 
  961  ifconfig
  962  nano cassandra.yaml 
  963  grep listen_address cassandra.yaml 
  964  grep listen_interface cassandra.yaml 
  965  grep broadcast_rpc_address cassandra.yaml 
  966  ps -u cassandra -f
  967  nano cassandra-env.sh
  968  ifconfig
  969  nano cassandra-env.sh 
  970  service cassandra restart
  971  ps -u cassandra
  972  sudo netstat -tulpn
  973  nodetool status
  974  nano cassandra-env.sh 
  975  grep jmxremote cassandra-env.sh
  976  less /etc/cassandra/jmxremote.password
  977  grep LOCAL_JMX cassandra-env.sh 
  978  echo $LOCAL_JMX
  979  nano cassandra-env.sh 
  980  cd /var/log/cassanda
  981  cd /var/log/cassandra
  982  ls
  983  ls -la
  984  grep jmx system.log
  985  ls /var/lib/cassandra
  986  ls
  987  ls -la
  988  less system.log
  989  less debug.log
  990  grep jmx debug.log
  991  sudo netstat -tulpn
  992  nodetool -p 3332 status
  993  cd ~
  994  nodetool -p 3332 snapshot gcplot
  995  ls -la
  996  cd /var/lib/cassandra
  997  ls
  998  cd data
  999  ls
 1000  cd gcplot
 1001  ls -la
 1002  cd gc_event-01d186e0c1bc11e6a114df861585bea6
 1003  ls -la
 1004  cd snapshots
 1005  ls -la
 1006  cd 1493360983071
 1007  ls -la
 1008  cd -
 1009  ls
 1010  du df -h
 1011  df -h
 1012  cd 1493360983071/
 1013  ls -la
 1014  cd ..
 1015  ls
 1016  cd ~
 1017  nodetool -p 3332 status
 1018  nodetool -p 3332 listsnapshots
 1019  nodetool
 1020  nodetool -p 3332 enablebackup
 1021  nodetool -p 3332 statusbackup
 1022  df -h
 1023  cd /var/lib/cassandra
 1024  nodetool -p 3332 statusbackup
 1025  ls
 1026  cd data
 1027  ls
 1028  cd gcplot
 1029  ls -la
 1030  cd gc_event-01d186e0c1bc11e6a114df861585bea6
 1031  ls -la
 1032  cd backups
 1033  ls -la
 1034  cd ..
 1035  ls -la
 1036  cd snapshots
 1037  ls -la
 1038  cd ..
 1039  cd snapshots/
 1040  ls -la
 1041  history | grep du
 1042  du df -h
 1043  du -sh .
 1044  cd ..
 1045  ls
 1046  cd backups/
 1047  ls -la
 1048  cd ..
 1049  ls -la
 1050  cd snapshots/
 1051  ls 
 1052  rm -rf 1493360983071/
 1053  cd ..
 1054  ls -la
 1055  cd backups
 1056  ls -la
 1057  cd ..
 1058  ls
 1059  cd gcplot
 1060  ls 
 1061  cd gc_event-01d186e0c1bc11e6a114df861585bea6
 1062  ls -la
 1063  cd backups
 1064  ls -la
 1065  cd ..
 1066  ls
 1067  cd ~
 1068  nodetool -p 3332 statusbackup
 1069  nodetool
 1070  nodetool | grep incremental
 1071  nodetool -p 3332 disablebackup
 1072  nodetool -p 3332 tablestats
 1073  nodetool -p 3332 snapshot gcplot
 1074  date -s
 1075  apt-get install tablesnap
 1076  pip install tablesnap
 1077  tablesnap
 1078  tablesnap -k AKIAICRUH6IDD2ZUFAOA -s fCWHRtsFTAbh5raFYaNAcHol++iqFguW3Ryu3YBM --aws-region eu-central-1 gcplot-cassandra /var/lib/cassandra/data/gcplot
 1079  tablesnap --recursive --auto-add --backup -k AKIAICRUH6IDD2ZUFAOA -s fCWHRtsFTAbh5raFYaNAcHol++iqFguW3Ryu3YBM --aws-region eu-central-1 gcplot-cassandra /var/lib/cassandra/data/gcplot
 1080  hostname -a
 1081  hostname
 1082  nano /etc/hostname
 1083  nano /etc/hosts
 1084  nano /etc/hostname
 1085  nano /etc/hosts
 1086  nano /etc/hostname
 1087  hostname
 1088  sysctl kernel.hostname
 1089  nano /etc/hostname
 1090  nano /etc/host
 1091  nano /etc/hosts
 1092  hostname
 1093  tablesnap --recursive --auto-add --backup --exclude=/snapshots/\|-tmp-\|cassandra.log -k AKIAICRUH6IDD2ZUFAOA -s fCWHRtsFTAbh5raFYaNAcHol++iqFguW3Ryu3YBM --aws-region eu-central-1 gcplot-cassandra /var/lib/cassandra/data/gcplot
 1094  cd /var/lib/cassandra/
 1095  ls
 1096  ls -la
 1097  cd data
 1098  ls
 1099  cd ..
 1100  ls
 1101  cd commitlog/
 1102  ls
 1103  ls -la
 1104  cd ..
 1105  ls
 1106  cd data
 1107  ls
 1108  cd gcplot
 1109  ls
 1110  ls -la
 1111  cd ..
 1112  du -sh /var/lib/cassandra/data/gcplot
 1113  cd ~
 1114  ls
 1115  nodetool
 1116  nodetool snapshot gcplot
 1117  ifconfig
 1118  history | grep cqlsh
 1119  nodetool --host csd.gcplot.com -u cassandra -pw DI82WGBGLF8eUw5lWt snapshot gcplot
 1120  nodetool -h 176.9.31.44 -u cassandra -pw DI82WGBGLF8eUw5lWt snapshot gcplot
 1121  nodetool status
 1122  cd /usr/share/cassandra/
 1123  ls
 1124  cd /etc/cassandra/
 1125  ls
 1126  nano cassandra-env.sh 
 1127  grep 'java.rmi.server.hostname' cassandra-env.sh 
 1128  nano cassandra-env.sh 
 1129  service cassandra restart
 1130  htop
 1131  service cassandra status
 1132  ps -u cassandra
 1133  cd /var/log/cassandra
 1134  s
 1135  ls
 1136  ls -la
 1137  less system.log
 1138  less debug.log
 1139  service cassandra stop
 1140  service cassandra start
 1141  service cassandra status
 1142  less system.log
 1143  ps -u cassandra
 1144  service cassandra stop
 1145  cd /etc/init.d
 1146  ls
 1147  ./cassandra start
 1148  ps -u cassandra
 1149  cd -
 1150  ls
 1151  cd /etc/cassandra/
 1152  ls
 1153  nano cassandra-env.sh
 1154  service cassandra stop
 1155  service cassandra start
 1156  ps -u cassandra
 1157  nano cassandra-env.sh
 1158  ps -u cassandra
 1159  cd /var/log/cassandra
 1160  ls
 1161  nano system.log 
 1162  less system.log 
 1163  ls -la
 1164  less debug.log
 1165  service cassandra stop
 1166  service cassandra start
 1167  ps -u cassandra
 1168  ls -la
 1169  ps -u cassandra
 1170  service cassandra stop
 1171  service cassandra start
 1172  ps -u cassandra
 1173  ls -la
 1174  service cassandra status
 1175  systemctl status
 1176  cd /var/log/upstart
 1177  cd /var/log/cassandra
 1178  ls
 1179  ls -la
 1180  service cassandra start
 1181  cassandra -f
 1182  su cassandra -c "cassandra -f"
 1183  ps -u cassandra
 1184  su cassandra -c "sudo cassandra -f"
 1185  ps -u cassandra
 1186  service cassandra start
 1187  ps -u cassandra
 1188  service cassandra start
 1189  ps -u cassandra
 1190  service cassandra stop
 1191  service cassandra start
 1192  ps -u cassandra
 1193  ls -la
 1194  ps -u cassandra
 1195  ls -la
 1196  cd /etc/cassandra
 1197  ls
 1198  nano cassandra-env.sh 
 1199  service cassandra stop
 1200  service cassandra start
 1201  ps -u cassandra
 1202  service cassandra stop
 1203  sstablescrub keyspace gcplot
 1204  service cassandra start
 1205  ps -u cassandra
 1206  cd /var/log/cassandra
 1207  ls
 1208  ls -la
 1209  service cassandra status
 1210  cassandra
 1211  sudo su cassandra
 1212  sudo -s
 1213  cd /var/log/cassandra/
 1214  ls
 1215  s -la
 1216  service csdbck start
 1217  ls 
 1218  ls -la
 1219  cd -
 1220  cd /var/log/cassandra
 1221  ls
 1222  less /etc/init.d/csdbck
 1223  ps -u cassandra
 1224  /etc/init.d/csdbck start
 1225  ls
 1226  less /tmp/csdbck.pid
 1227  su cassandra -c "ls"
 1228  su cassandra -c "echo test"
 1229  ps -u cassandra
 1230  less /etc/passwd
 1231  less /tmp/csdbck.pid
 1232  less /etc/init.d/csdbck
 1233  service csdbck start
 1234  ps -u cassandra
 1235  ls -la
 1236  less /etc/init.d/csdbck
 1237  /etc/init.d/csdbck start
 1238  ps -u cassandra
 1239  ls
 1240  less csdbck.log
 1241  /etc/init.d/csdbck stop
 1242  ps -u cassandra
 1243  service csdbck start
 1244  ps -u cassandra
 1245  systemctl daemon-reload
 1246  service csdbck start
 1247  ps -u cassandra
 1248  service csdbck status
 1249  service csdbck stop
 1250  service csdbck status
 1251  ls /tmp
 1252  service csdbck start
 1253  ps -u cassandra
 1254  ls
 1255  less csdbck.log
 1256  ps -u cassandra
 1257  cd /opt
 1258  ls
 1259  cd orientdb/
 1260  ls
 1261  cd databases/
 1262  ls
 1263  cd ..
 1264  ls
 1265  cd config
 1266  ls
 1267  ls -la
 1268  less orientdb-server-config.xml 
 1269  less automatic-backup.json
 1270  nano orientdb-server-config.xml 
 1271  ls
 1272  less automatic-backup.json
 1273  nano orientdb-server-config.xml 
 1274  less automatic-backup.json
 1275  ls
 1276  cd ..
 1277  ls
 1278  service orientdb status
 1279  service orientdb restart
 1280  service orientdb status
 1281  ls -la
 1282  cd /var/lib/orientdb
 1283  ps -u orientdb
 1284  service orientdb stop
 1285  service orientdb start
 1286  ps -u orientdb
 1287  ls -la
 1288  cd gcplot
 1289  ls -la
 1290  cd /opt/orientdb/
 1291  ls -la
 1292  cd /var/log/orientdb/
 1293  ls -la
 1294  less orientdb.log
 1295  less orientdb.err
 1296  cd /opt/orientdb/
 1297  ls
 1298  cd config
 1299  ls -la
 1300  less automatic-backup.json
 1301  cd /opt/orientdb
 1302  ls
 1303  cd config
 1304  ls
 1305  nano automatic-backup.json 
 1306  service orientdb stop
 1307  service orientdb start
 1308  ps -u orientdb
 1309  cd ..
 1310  ls 
 1311  cd /var/lib/orientdb/
 1312  ls 
 1313  ls -la
 1314  cd gcplot
 1315  ls -la
 1316  cd ..
 1317  ls
 1318  cd /opt/orientdb
 1319  ls
 1320  cd /var/log/orientdb/
 1321  ls
 1322  ls -la
 1323  less 
 1324  less orientdb.log
 1325  less orientdb.err
 1326  cd /opt/orientdb/
 1327  s
 1328  ls
 1329  cd config/
 1330  ls
 1331  nano automatic-backup.json 
 1332  service orientdb stop
 1333  service orientdb start
 1334  ps -u orientdb
 1335  service orientdb start
 1336  ps -u orientdb
 1337  nano automatic-backup.json 
 1338  service orientdb stop
 1339  service orientdb start
 1340  ps -u orientdb
 1341  cd /var/log/orientdb/
 1342  ls
 1343  ls -la
 1344  less orientdb.err
 1345  cd /opt/orientdb/
 1346  ls
 1347  cd bin
 1348  ls
 1349  cd .
 1350  cd ..
 1351  ls
 1352  cd config/
 1353  ls
 1354  nano automatic-backup.json 
 1355  service orientdb stop
 1356  service orientdb start
 1357  ps -u orientdb
 1358  cd /var/log/orientdb/
 1359  ls
 1360  ls -la
 1361  less orientdb.err
 1362  cd /var/log/orientdb
 1363  ls
 1364  ls -la
 1365  less orientdb.err
 1366  cd /var/lib/orientdb/
 1367  ls
 1368  ls -la
 1369  cd backup
 1370  ls
 1371  ls -la
 1372  cd ..
 1373  ls
 1374  ls -la
 1375  cd /opt/orientdb
 1376  ls
 1377  cd config
 1378  ls
 1379  less automatic-backup.json
 1380  cd ~
 1381  sync
 1382  sync ?
 1383  sync --help
 1384  ps -u orientdb
 1385  ps -u cassandra
 1386  cd /var/orientdb
 1387  ls
 1388  cd ..
 1389  ls
 1390  l s-la
 1391  ls -la
 1392  cd orientdb
 1393  ls -la
 1394  cd .aws
 1395  ls
 1396  less config
 1397  less credentials 
 1398  crontab -l
 1399  sudo su orientdb
 1400  cd /var/lib/orientdb/backup
 1401  ls
 1402  rm -rf text.txt
 1403  ls
 1404  cd /opt/orientdb
 1405  s
 1406  ls
 1407  cd config
 1408  ls
 1409  nano automatic-backup.json 
 1410  service orientdb stop
 1411  service orientdb start
 1412  ps -u orientdb
 1413  cd /var/lib/orientdb
 1414  ls
 1415  cd backup
 1416  ls -la
 1417  history | grep cqlsh
 1418  cqlsh csd.gcplot.com -u cassandra -p DI82WGBGLF8eUw5lWt
 1419  htop
 1420  cqlsh csd.gcplot.com -u cassandra -p DI82WGBGLF8eUw5lWt
 1421  cd /var/lib/orientdb
 1422  ls
 1423  cd backup
 1424  ls
 1425  ls -la
 1426  sudo su orientdb
 1427  htop
 1428  sudo su orientdb
 1429  history | cqlsh
 1430  history | grepcqlsh
 1431  history | grep cqlsh
 1432  cqlsh csd.gcplot.com -u cassandra -p DI82WGBGLF8eUw5lWt
 1433  service csdbck status
 1434  ps -u cassandra
 1435  grep Hugepagesize /proc/meminfo
 1436  less /proc/meminfo
 1437  history | grep cqlsh
 1438  cqlsh csd.gcplot.com -u cassandra -p DI82WGBGLF8eUw5lWt
 1439  ps -u cassandra
 1440  less /var/log/cassandra/csdbck.log
 1441  cd /var/lib/cassandra/data/gcplot/
 1442  ls
 1443  ls -la
 1444  cd gc_event-01d186e0c1bc11e6a114df861585bea6
 1445  ls -lta
 1446  find .
 1447  find . -printf "%T@ %Tc %p\n" | sort -n
 1448  cd ..
 1449  ls
 1450  cd gc_analyse-01b60fa0c1bc11e6a114df861585bea6/
 1451  find . -printf "%T@ %Tc %p\n" | sort -n
 1452  cd ..
 1453  ls
 1454  cd gc_event-01d186e0c1bc11e6a114df861585bea6/
 1455  ls
 1456  cd ~
 1457  ls
 1458  history | grep nodetool
 1459  nodetool status
 1460  nodetool -h 176.9.31.44 -u cassandra -pw DI82WGBGLF8eUw5lWt status
 1461  nodetool -p 3332 status
 1462  nodetool -p 3332 flush
 1463  cd /var/lib/cassandra/data/gcplot/gc_event-01d186e0c1bc11e6a114df861585bea6
 1464  ls
 1465  ls -lta
 1466  less /var/log/cassandra/csdbck.log
 1467  history 
 1468  nodetool -p 3332 flush
 1469  nodetool -p 3332
 1470  nodetool -p 3332 version
 1471  echo "deb http://www.apache.org/dist/cassandra/debian 310x main" | sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list
 1472  curl https://www.apache.org/dist/cassandra/KEYS | sudo apt-key add -
 1473  sudo apt-get update
 1474  service cassandra stop
 1475  apt-get install cassandra
 1476  apt-get -f install cassandra
 1477  apt-get install cassandra
 1478  apt-get install --only-upgrade cassandra
 1479  apt-get install
 1480  apt-get install -f
 1481  apt-get install --only-upgrade cassandra
 1482  service cassandra start
 1483  ps -u cassandra
 1484  df -h
 1485  cd /boot
 1486  ls
 1487  ls -la
 1488  uname -r 
 1489  sudo apt autoclean && sudo apt autoremove
 1490  df -h
 1491  sudo apt install byobu
 1492  sudo apt-mark hold linux-image-generic linux-headers-generic
 1493  sudo apt install byobu
 1494  nano /etc/apt/preferences
 1495  apt-get install
 1496  apt-get -f install
 1497  cd /boot
 1498  uname
 1499  uname -r
 1500  ls -la
 1501  rm -rf vmlinuz-4.4.0-53-generic
 1502  rm -rf System.map-4.4.0-53-generic
 1503  rm -rf initrd.img-4.4.0-53-generic
 1504  rm -rf config-4.4.0-53-generic
 1505  rm -rf abi-4.4.0-53-generic
 1506  df -h
 1507  rm -rf vmlinuz-4.4.0-57-generic && rm -rf System.map-4.4.0-57-generic && rm -rf initrd.img-4.4.0-57-generic && rm -rf config-4.4.0-57-generic && rm -rf abi-4.4.0-57-generic
 1508  rm -rf vmlinuz-4.4.0-59-generic && rm -rf System.map-4.4.0-59-generic && rm -rf initrd.img-4.4.0-59-generic && rm -rf config-4.4.0-59-generic && rm -rf abi-4.4.0-59-generic
 1509  df -h
 1510  rm -rf vmlinuz-4.4.0-62-generic && rm -rf System.map-4.4.0-62-generic && rm -rf initrd.img-4.4.0-62-generic && rm -rf config-4.4.0-62-generic && rm -rf abi-4.4.0-62-generic
 1511  df -h
 1512  apt-get -f install
 1513  ls -la
 1514  df -h
 1515  rm -rf vmlinuz-4.4.0-63-generic && rm -rf System.map-4.4.0-63-generic && rm -rf initrd.img-4.4.0-63-generic && rm -rf config-4.4.0-63-generic && rm -rf abi-4.4.0-63-generic
 1516  rm -rf vmlinuz-4.4.0-64-generic && rm -rf System.map-4.4.0-64-generic && rm -rf initrd.img-4.4.0-64-generic && rm -rf config-4.4.0-64-generic && rm -rf abi-4.4.0-64-generic
 1517  rm -rf vmlinuz-4.4.0-66-generic && rm -rf System.map-4.4.0-66-generic && rm -rf initrd.img-4.4.0-66-generic && rm -rf config-4.4.0-66-generic && rm -rf abi-4.4.0-66-generic
 1518  df -h
 1519  apt-get -f install
 1520  df -h
 1521  service cassandra stop
 1522  apt-get install --only-upgrade cassandra
 1523  service cassandra start
 1524  ps -u cassandra
 1525  nodetool -p 3332 version
 1526  echo "deb http://www.apache.org/dist/cassandra/debian 311x main" | sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list
 1527  sudo apt-get update
 1528  nodetool -p 3332 version
 1529  history | grep 3332
 1530  nodetool -p 3332 flush
 1531  ps -u cassandra
 1532  cd /var/log/cassandra
 1533  ls
 1534  ls -la
 1535  less gc.log.0.current
 1536  df -h
 1537  history | grep nodetoo
 1538  nodetool -p 3332 flush
 1539  ps -u cassandra
 1540  cd /var/log/cassandra
 1541  ls
 1542  ls -la
 1543  less csdbck.log
 1544  cd /var/lib/cassandra
 1545  ls
 1546  cd data
 1547  ls
 1548  cd gcplot/
 1549  ls
 1550  cd gc_event-01d186e0c1bc11e6a114df861585bea6/
 1551  ls
 1552  ls -lta
 1553  service csdbck stop
 1554  service csdbck start
 1555  cd /var/log/cassandra/
 1556  ls
 1557  less csdbck.log 
 1558  ls -la
 1559  ps -u cassandra
 1560  less /tmp/csdbck.pid
 1561  ls -la
 1562  service csdbck stop
 1563  less /tmp/csdbck.pid
 1564  ps -u cassandra
 1565  mv csdbck.log _cb.log
 1566  ls -la
 1567  service csdbck start
 1568  ls -la
 1569  less csdbck.log
 1570  ps -u cassandra
 1571  ls -la
 1572  less /etc/init.d/cdfbck
 1573  less /etc/init.d/csdbck
 1574  service csdbck stop
 1575  tablesnap --recursive --auto-add --backup --exclude=/snapshots/\|-tmp-\|cassandra.log -k AKIAICRUH6IDD2ZUFAOA -s fCWHRtsFTAbh5raFYaNAcHol++iqFguW3Ryu3YBM --aws-region eu-central-1 gcplot-cassandra /var/lib/cassandra/data/gcplot
 1576  sudo su cassandra
 1577  su cassandra -s /bin/bash -c "nohup tablesnap --recursive --auto-add --backup --exclude=/snapshots/\|-tmp-\|cassandra.log -k {{ s3_key }} -s {{ s3_secret }} --aws-region eu-central-1 {{ s3_bucket }} {{ data_dir }}/{{ keyspace }} >> /var/log/cassandra/csdbck.log"
 1578  ps -u cassandra
 1579  less /etc/init.d/csdbck
 1580  su cassandra -s /bin/bash -c "nohup tablesnap --recursive --auto-add --backup --exclude=/snapshots/\|-tmp-\|cassandra.log -k AKIAICRUH6IDD2ZUFAOA -s fCWHRtsFTAbh5raFYaNAcHol++iqFguW3Ryu3YBM --aws-region eu-central-1 gcplot-cassandra /var/lib/cassandra/data/gcplot >> /var/log/cassandra/csdbck.log"
 1581  ls
 1582  ls -la
 1583  less csdbck.log 
 1584  rm -rf csdbck.log 
 1585  su cassandra -s /bin/bash -c "nohup tablesnap --recursive --auto-add --backup --exclude=/snapshots/\|-tmp-\|cassandra.log -k AKIAICRUH6IDD2ZUFAOA -s fCWHRtsFTAbh5raFYaNAcHol++iqFguW3Ryu3YBM --aws-region eu-central-1 gcplot-cassandra /var/lib/cassandra/data/gcplot >> /var/log/cassandra/csdbck.log &"
 1586  ls -la
 1587  less csdbck.log 
 1588  ps -u cassandra
 1589  kill 18692
 1590  ps -u cassandra
 1591  ls -la
 1592  rm -rf csdbck.log 
 1593  ls -la
 1594  su cassandra -s /bin/bash -c "nohup tablesnap --recursive --auto-add --backup --exclude=/snapshots/\|-tmp-\|cassandra.log -k AKIAICRUH6IDD2ZUFAOA -s fCWHRtsFTAbh5raFYaNAcHol++iqFguW3Ryu3YBM --aws-region eu-central-1 gcplot-cassandra /var/lib/cassandra/data/gcplot >> /var/log/cassandra/csdbck.log & echo \$! > /tmp/csdbck.pid"
 1595  ls -la
 1596  less csdbck.log 
 1597  less /etc/init.d/csdbck 
 1598  echo $USER
 1599  less /etc/init.d/csdbck 
 1600  ps -u cassandra
 1601  kill 18743
 1602  ls -la
 1603  rm -rf csdbck.log 
 1604  service csdbck start
 1605  ps -u cassandra
 1606  ls -la
 1607  service csdbck start
 1608  ps -u cassandra
 1609  nano /etc/init.d/csdbck 
 1610  rm -rf /tmp/csdbck.pid 
 1611  service csdbck start
 1612  ls -la
 1613  ps -u cassandra
 1614  systemctl daemon-reload
 1615  service csdbck start
 1616  ps -u cassandra
 1617  cd /tmp
 1618  ls
 1619  cd -
 1620  ls
 1621  ls -la
 1622  service csdbck start
 1623  ps -u cassandra
 1624  service csdbck stop
 1625  ./etc/init.d/csdbck start
 1626  cd /etc/init.d
 1627  ls
 1628  ./csdbck start
 1629  ps -u cassandra
 1630  cd -
 1631  ls
 1632  ls -la
 1633  less csdbck.log
 1634  cd -
 1635  ./csdbck stop
 1636  ps -u cassandra
 1637  service csdbck start
 1638  ps -u cassandra
 1639  cd ~
 1640  cd /var/log/cassandra/
 1641  ls
 1642  ls -la
 1643  less csdbck.log 
 1644  df -h
 1645  htop
 1646  history >> history_csd.txt
```