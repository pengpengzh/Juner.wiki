Welcome to the Juner wiki!
2.执行步骤

1)初始化batterystats数据

adb shell dumpsys batterystats--reset

2）拔掉手机，操作app，操作完成后，重新连接手机，执行下面的命令，收集系统整体的Battery数据:

adb shell dumpsys batterystats > batterystats.txt

3）得到这些数据后，这个时候使用我们的battery-historian来生成我们可见HTML报告:

python historian.py batterystats.txt > batterystats.html

获取PID：
ps |grep zz.dela.cmcc.traffic

获取Uid：
cat /proc/7190/status


Uid:    10255   10255   10255   10255

获取应用流量消耗（WIFI）
adb shell cat /proc/net/xt_qtaguid/stats |grep 10255

获取应用（UID）下接收的流量：单位为字节
cat /proc/net/xt_qtaguid/stats |grep 10255 |awk '{tx_bytes+=$6}END{print tx_bytes}

adb shell cat /proc/net/xt_qtaguid/stats |grep 10255|awk '{tx_bytes+=$8}END{print tx_bytes}




获取流量数据： 
1、tcpdump＋wireshark 
2、/proc/net/目录下相关文件 
cat /proc/net/dev 获取系统的流量信息 
3、查询应用的pid： adb shell ps | grep tataufo #如：31002 
通过PID获取该应用的流量数据： adb shell cat /proc/31002/net/dev 
（wlan0代表wifi上传下载量标识, 单位是字节可以/1024换算成KB, 打开手机飞行模式再关掉就可以将wlan0中的值初始化0） 
4、查询应用的pid： adb shell ps | grep tataufo #如：31002 
通过PID获取UID：adb shell cat /proc//status 
通过UID获取：adb shell cat /proc/net/xt_qtaguid/stats | grep 31002 
5、通过adb shell dumpsys package来获取应用的uid信息，然后在未操作应用之前，通过查看 ： 
adb shell cat /proc/uid_stat/uid/tcp_rcv 
adb shell cat /proc/uid_stat/uid/tcp_snd 
获取到应用的起始的接收及发送的流量，然后我们再操作应用，再次通过上述2条命令可以获取到应用的结束的接收及发送的流量，通过相减及得到应用的整体流量消耗 

