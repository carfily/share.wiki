#!/bin/bash

LOGNAME=control_dispatcher.log

DIR="$(cd "$( dirname "$0" )" && pwd)"

logfile=$DIR/$LOGNAME

serverip=$1

disid=$2

action=$3

servername=`cat $DIR/control_dispatcher.conf|grep $serverip|grep $disid|awk '{print $3}'`


if [ -n "$servername" ]
then
  if [ "$action" == "stop" ]
  then
        ssh $serverip "systemctl stop  $servername"
        echo `date +"%Y-%m-%d %H:%M:%S"` "$ip上dispatcherid为$disid的服务已停止！" | tee -a $logfile
  fi
  if [ "$action"  == "start" ]
  then
        statusfile=`mktemp`
        ssh $serverip "systemctl start  $servername"
        ##循环次数
        cnt=0
        while [ $cnt -le 3 ]
        do
                sleep 10
                ssh $serverip systemctl status $servername > $statusfile
                cat $statusfile |grep Active|grep "active (running)" > /dev/null
                if [[ $? -eq 0 ]]
                then
                   echo `date +"%Y-%m-%d %H:%M:%S"` "$ip上dispatcherid为$disid的服务已启动！" | tee -a $logfile
                   rm -rf $statusfile
                   exit 0
                else
                  cnt=`expr $cnt + 1 `
                fi
                if [[ $cnt -ge 3 ]]
                then
                   echo `date +"%Y-%m-%d %H:%M:%S"` "$ip上dispatcherid为$disid的服务启动失败！" | tee -a $logfile
                   rm -rf $statusfile
                   exit 2
                fi
        done

  fi
else
  echo `date +"%Y-%m-%d %H:%M:%S"` "当前ip和dispatcherid未找到匹配服务，请重新配置control_dispatcher.conf" | tee -a $logfile
  exit -1
fi`

`